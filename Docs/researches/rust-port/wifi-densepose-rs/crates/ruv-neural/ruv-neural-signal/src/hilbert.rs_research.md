# hilbert.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/hilbert.rs`
- **大小**: 4,475 bytes
- **所属 crate**: `ruv-neural-signal`
- **模块角色**: Hilbert 变换与瞬时特征提取

---

## 1. 场景与职责

### 1.1 核心职责
`hilbert.rs` 实现基于 FFT 的 Hilbert 变换，用于：
- **解析信号构造**: 从实信号构造复解析信号
- **瞬时相位提取**: 计算信号的时变相位
- **瞬时幅度提取**: 计算信号的包络（振幅调制）

### 1.2 应用场景
- **相位锁定值 (PLV) 计算**: 测量神经信号相位同步
- **幅度包络相关 (AEC)**: 分析振幅调制相关性
- **瞬时频率估计**: 用于时频分析
- **单边带调制**: 信号处理应用

### 1.3 在系统架构中的位置
```
实信号 → [hilbert.rs 变换] → 解析信号 → connectivity.rs (PLV/AEC)
                    ↓
            instantaneous_phase/amplitude
                    ↓
            artifact.rs / spectral.rs
```

---

## 2. 功能点目的

### 2.1 Hilbert 变换
**目的**: 将实信号转换为解析信号（单边频谱）

**数学定义**:
```
z(t) = x(t) + j * H[x](t)
```
其中 `H[x]` 是 x(t) 的 Hilbert 变换

**频域实现原理**:
1. FFT 将信号转换到频域
2. 零化负频率，正频率乘以 2
3. DC 和 Nyquist 频率保持不变
4. IFFT 转换回时域

### 2.2 瞬时相位提取
**目的**: 获取信号的时变相位信息

**计算**:
```
phase(t) = arg(z(t)) = atan2(imag(z(t)), real(z(t)))
```

**范围**: (-π, π]

### 2.3 瞬时幅度提取
**目的**: 获取信号的包络（振幅调制）

**计算**:
```
amplitude(t) = |z(t)| = sqrt(real(z(t))^2 + imag(z(t))^2)
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// FFT 规划器线程本地缓存
thread_local! {
    static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
}

/// 解析信号: Vec<Complex<f64>>
/// 其中 Complex { re: 原始信号, im: Hilbert 变换 }
```

### 3.2 FFT-based Hilbert 变换算法

```rust
pub fn hilbert_transform(signal: &[f64]) -> Vec<Complex<f64>> {
    let n = signal.len();
    if n == 0 { return Vec::new(); }
    
    // 获取 FFT 规划器
    let (fft_forward, fft_inverse) = FFT_PLANNER.with(|planner| {
        let mut planner = planner.borrow_mut();
        (planner.plan_fft_forward(n), planner.plan_fft_inverse(n))
    });
    
    // 正向 FFT
    let mut spectrum: Vec<Complex<f64>> = signal.iter()
        .map(|&x| Complex::new(x, 0.0))
        .collect();
    fft_forward.process(&mut spectrum);
    
    // 构造解析信号频谱
    if n > 1 {
        let half = n / 2;
        for k in 1..half {
            spectrum[k] *= 2.0;  // 正频率乘以 2
        }
        for k in (half + 1)..n {
            spectrum[k] = Complex::new(0.0, 0.0);  // 负频率置零
        }
        // Nyquist 频率 (k=half) 保持不变
    }
    
    // 逆 FFT
    fft_inverse.process(&mut spectrum);
    
    // 归一化 (rustfft 使用非归一化变换)
    let inv_n = 1.0 / n as f64;
    for s in &mut spectrum {
        *s *= inv_n;
    }
    
    spectrum
}
```

### 3.3 频域操作详解

| 频率分量 | 索引范围 | 操作 | 结果 |
|----------|----------|------|------|
| DC (0 Hz) | k = 0 | 乘以 1 | 保持不变 |
| 正频率 | 1 ≤ k < n/2 | 乘以 2 | 幅度加倍 |
| Nyquist | k = n/2 (n 偶数) | 乘以 1 | 保持不变 |
| 负频率 | n/2 < k < n | 乘以 0 | 置零 |

**效果**: 单边频谱，时域解析信号

### 3.4 瞬时特征计算

```rust
/// 瞬时相位
pub fn instantaneous_phase(signal: &[f64]) -> Vec<f64> {
    hilbert_transform(signal)
        .iter()
        .map(|z| z.im.atan2(z.re))  // atan2(y, x) 返回 (-π, π]
        .collect()
}

/// 瞬时幅度
pub fn instantaneous_amplitude(signal: &[f64]) -> Vec<f64> {
    hilbert_transform(signal)
        .iter()
        .map(|z| z.norm())  // sqrt(re^2 + im^2)
        .collect()
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| 无 | - | 本模块无内部模块依赖 |

### 4.2 外部依赖
| 依赖项 | crate | 用途 |
|--------|-------|------|
| `FftPlanner` | `rustfft` | FFT 规划 |
| `Complex` | `num-complex` | 复数类型 |

### 4.3 调用方
| 调用方 | 路径 | 调用函数 |
|--------|------|----------|
| `connectivity.rs` | `src/connectivity.rs` | `hilbert_transform`, `instantaneous_amplitude` |
| `benchmarks.rs` | `benches/benchmarks.rs` | `hilbert_transform` |

### 4.4 关键代码行

**FFT 规划器缓存** (行 15-17):
```rust
thread_local! {
    static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
}
```

**解析信号频谱构造** (行 47-56):
```rust
if n > 1 {
    let half = n / 2;
    for k in 1..half {
        spectrum[k] *= 2.0;
    }
    for k in (half + 1)..n {
        spectrum[k] = Complex::new(0.0, 0.0);
    }
}
```

**归一化处理** (行 61-65):
```rust
let inv_n = 1.0 / n as f64;
for s in &mut spectrum {
    *s *= inv_n;
}
```

---

## 5. 依赖与外部交互

### 5.1 公共 API
```rust
/// 计算解析信号
pub fn hilbert_transform(signal: &[f64]) -> Vec<Complex<f64>>;

/// 计算瞬时相位（弧度，范围 (-π, π]）
pub fn instantaneous_phase(signal: &[f64]) -> Vec<f64>;

/// 计算瞬时幅度（包络）
pub fn instantaneous_amplitude(signal: &[f64]) -> Vec<f64>;
```

### 5.2 使用示例
```rust
use ruv_neural_signal::{hilbert_transform, instantaneous_amplitude, instantaneous_phase};

let signal: Vec<f64> = /* 输入信号 */;

// 获取解析信号
let analytic = hilbert_transform(&signal);

// 提取包络
let envelope = instantaneous_amplitude(&signal);

// 提取相位
let phase = instantaneous_phase(&signal);
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 影响 |
|------|------|------|
| FFT 规划器竞争 | `RefCell` 在并发访问时可能 panic | 多线程环境下崩溃 |
| 边缘效应 | FFT 假设信号周期性，边界处不连续导致频谱泄漏 | 瞬时特征在边界处不准确 |
| 长度非 2 的幂 | 非 2 的幂长度降低 FFT 效率 | 性能下降 |
| 数值精度 | 大信号长度时浮点误差累积 | 精度降低 |

### 6.2 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 空信号 | 返回空 Vec |
| 单点信号 | 正常处理（n=1 时跳过频域操作） |
| 长信号 | 无长度限制，但内存消耗随长度线性增长 |

### 6.3 改进建议

#### 高优先级
1. **线程安全**: 使用 `Mutex` 或每线程独立 FFT 规划器
   ```rust
   // 方案 1: Mutex
   static FFT_PLANNER: Mutex<RefCell<FftPlanner<f64>>> = Mutex::new(...);
   
   // 方案 2: 线程独立（推荐）
   thread_local! {
       static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
   }
   ```

2. **信号预处理**: 添加窗函数减少边缘效应
   ```rust
   fn hilbert_transform_windowed(signal: &[f64]) -> Vec<Complex<f64>> {
       let windowed: Vec<f64> = apply_window(signal, WindowType::Hann);
       hilbert_transform(&windowed)
   }
   ```

3. **分段处理**: 支持长信号的分段 Hilbert 变换
   ```rust
   pub fn hilbert_transform_overlap_add(signal: &[f64], segment_size: usize) -> Vec<Complex<f64>>;
   ```

#### 中优先级
4. **缓存优化**: 对相同长度的信号缓存 FFT 规划器
5. **SIMD 优化**: 利用 SIMD 加速复数运算
6. **相位解卷绕**: 提供 `instantaneous_phase_unwrapped` 函数

#### 低优先级
7. **时域实现**: 提供 FIR Hilbert 变换器作为替代（适合实时流处理）
8. **GPU 加速**: 使用 CUDA/OpenCL 加速大规模变换

### 6.4 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 说明 |
|------|-----------|-----------|------|
| Hilbert 变换 | O(N log N) | O(N) | FFT 主导 |
| 瞬时相位 | O(N log N) | O(N) | 包含 Hilbert 变换 |
| 瞬时幅度 | O(N log N) | O(N) | 包含 Hilbert 变换 |

**优化建议**:
- 对于连续调用，缓存 `hilbert_transform` 结果避免重复计算
- 使用 `connectivity.rs` 中的 `compute_all_pairs` 模式预计算解析信号

### 6.5 测试覆盖

当前测试 (行 90-146):
- `hilbert_of_cosine_gives_sine`: 验证 cos 的 Hilbert 变换为 sin
- `instantaneous_amplitude_of_constant_frequency`: 验证纯余弦信号包络为常数 1.0
- `empty_signal`: 空信号处理

**测试缺口**:
- 相位提取精度测试
- 多频率信号测试
- 数值稳定性测试
- 性能基准测试

---

## 7. 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 算法步骤清晰，注释完善 |
| 可维护性 | ★★★★☆ | 实现简洁，但并发安全性需改进 |
| 性能 | ★★★★☆ | FFT 高效，但规划器缓存可优化 |
| 健壮性 | ★★★☆☆ | 边界处理完善，但并发风险存在 |
| 测试覆盖 | ★★★☆☆ | 基本功能覆盖，边界测试不足 |

---

## 8. 数学参考

### 8.1 Hilbert 变换定义
```
H[x](t) = (1/π) * P.V. ∫ x(τ) / (t - τ) dτ
```

### 8.2 解析信号性质
- 单边频谱（无负频率成分）
- 实部 = 原始信号
- 虚部 = Hilbert 变换

### 8.3 瞬时频率
```
f_inst(t) = (1/2π) * dφ/dt
```
其中 φ(t) 是瞬时相位

---

*文档生成时间: 2026-04-05*
*分析器: executor=kimi; model=k2p5*
