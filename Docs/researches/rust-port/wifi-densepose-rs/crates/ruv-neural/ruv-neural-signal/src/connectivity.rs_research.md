# connectivity.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/connectivity.rs`
- **大小**: 15,609 bytes
- **所属 crate**: `ruv-neural-signal`
- **模块角色**: 跨通道连接性度量计算

---

## 1. 场景与职责

### 1.1 核心职责
`connectivity.rs` 实现神经信号间的功能连接性度量，包括：
- **相位锁定值 (PLV)**: 测量两信号间相位同步程度
- **幅度平方相干 (Magnitude-squared Coherence)**: 频域相关性
- **虚部相干 (Imaginary Coherence)**: 对体积传导伪影鲁棒
- **幅度包络相关 (AEC)**: 振幅调制相关性
- **全连接矩阵计算**: 优化多通道成对计算

### 1.2 应用场景
- 脑网络构建（Brain Graph Construction）
- 认知状态解码（Cognitive State Decoding）
- 癫痫灶定位（Seizure Focus Localization）
- 神经反馈系统（Neurofeedback Systems）

### 1.3 在系统架构中的位置
```
预处理信号 → [connectivity.rs 计算连接性] → BrainGraph → Mincut → 认知状态解码
                    ↑
         被 pipeline.rs 和 integration tests 调用
```

---

## 2. 功能点目的

### 2.1 相位锁定值 (PLV)
**目的**: 量化两信号间相位同步的稳定性

**数学定义**:
```
PLV = |mean(exp(j * (phase_a - phase_b)))|
```

**解释**:
- PLV = 1.0: 完美相位同步
- PLV ~ 0.0: 无一致相位关系

**实现步骤**:
1. 带通滤波（指定频带）
2. Hilbert 变换提取瞬时相位
3. 计算相位差的复指数平均值
4. 取模得到 PLV

### 2.2 幅度平方相干 (Coherence)
**目的**: 测量频域线性相关性

**数学定义**:
```
Coh(f) = |S_ab(f)|^2 / (S_aa(f) * S_bb(f))
```

**实现方法**: Welch 方法
- 重叠 Hann 窗分段（50% 重叠）
- 每段 FFT 计算周期图
- 跨段平均得到功率谱估计

### 2.3 虚部相干 (Imaginary Coherence)
**目的**: 消除体积传导引起的零延迟相关性

**数学定义**:
```
ImCoh(f) = Im(S_ab(f)) / sqrt(S_aa(f) * S_bb(f))
```

**优势**: 体积传导产生纯实数相关性，虚部对其不敏感

### 2.4 幅度包络相关 (AEC)
**目的**: 测量振幅调制的时间相关性

**实现步骤**:
1. 带通滤波
2. Hilbert 变换提取幅度包络
3. Pearson 相关系数计算

### 2.5 全连接矩阵计算 (`compute_all_pairs`)
**目的**: 高效计算多通道所有成对连接性

**优化策略**:
- 预计算所有通道的解析信号/包络（避免重复 FFT）
- N 通道各变换一次，而非 (N-1) 次
- 时间复杂度: O(N^2 * L) → O(N * L * log L + N^2 * L)

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 连接性度量类型枚举
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum ConnectivityMetric {
    Plv,  // 相位锁定值
    Aec,  // 幅度包络相关
}

/// FFT 规划器线程本地缓存
thread_local! {
    static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
}
```

### 3.2 核心算法实现

#### PLV 计算流程
```rust
pub fn phase_locking_value(
    signal_a: &[f64],
    signal_b: &[f64],
    sample_rate: f64,
    band: FrequencyBand,
) -> f64 {
    // 1. 输入验证（NaN/Inf 检查）
    // 2. 带通滤波
    let bp = BandpassFilter::new(2, low, high, sample_rate);
    let filtered_a = bp.apply(&signal_a[..n]);
    let filtered_b = bp.apply(&signal_b[..n]);
    
    // 3. Hilbert 变换
    let analytic_a = hilbert_transform(&filtered_a);
    let analytic_b = hilbert_transform(&filtered_b);
    
    // 4. 计算相位差复指数和
    let mut sum = Complex::new(0.0, 0.0);
    for i in 0..n {
        let phase_a = analytic_a[i].im.atan2(analytic_a[i].re);
        let phase_b = analytic_b[i].im.atan2(analytic_b[i].re);
        let diff = phase_a - phase_b;
        sum += Complex::new(diff.cos(), diff.sin());
    }
    
    // 5. 取模归一化
    (sum / n as f64).norm()
}
```

#### Welch 功率谱估计
```rust
// 窗口参数
let window_size = 256.min(n);
let overlap = window_size / 2;  // 50% 重叠
let hop = window_size - overlap;
let window = hann_window(window_size);

// 分段处理
while start + window_size <= n {
    // 加窗
    let mut fa: Vec<Complex<f64>> = (0..window_size)
        .map(|i| Complex::new(signal_a[start + i] * window[i], 0.0))
        .collect();
    
    // FFT
    fft.process(&mut fa);
    
    // 累积功率谱
    for k in 0..num_freqs {
        saa[k] += fa[k].norm_sqr();
        sab[k] += fa[k] * fb[k].conj();
    }
    num_segments += 1;
    start += hop;
}
```

#### Pearson 相关系数
```rust
fn pearson_correlation(a: &[f64], b: &[f64]) -> f64 {
    let mean_a = a[..n].iter().sum::<f64>() / n as f64;
    let mean_b = b[..n].iter().sum::<f64>() / n as f64;
    
    let mut cov = 0.0;
    let mut var_a = 0.0;
    let mut var_b = 0.0;
    
    for i in 0..n {
        let da = a[i] - mean_a;
        let db = b[i] - mean_b;
        cov += da * db;
        var_a += da * da;
        var_b += db * db;
    }
    
    cov / (var_a * var_b).sqrt()
}
```

### 3.3 优化实现细节

#### 预计算优化 (`compute_all_pairs`)
```rust
ConnectivityMetric::Plv => {
    // 预计算所有通道的解析信号
    let analytic_signals: Vec<Vec<Complex<f64>>> = data
        .data
        .iter()
        .map(|ch| {
            let filtered = bp.apply(&ch[..n.min(ch.len())]);
            hilbert_transform(&filtered)
        })
        .collect();
    
    // 成对计算 PLV（使用预计算结果）
    for i in 0..nc {
        for j in (i + 1)..nc {
            // 直接使用 analytic_signals[i] 和 analytic_signals[j]
            // 无需重复滤波和 Hilbert 变换
        }
    }
}
```

#### Hann 窗生成
```rust
fn hann_window(length: usize) -> Vec<f64> {
    (0..length)
        .map(|i| 0.5 * (1.0 - (2.0 * PI * i as f64 / (length - 1).max(1) as f64).cos()))
        .collect()
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BandpassFilter` | `crate::filter` | 频带滤波 |
| `hilbert_transform` | `crate::hilbert` | 解析信号提取 |
| `instantaneous_amplitude` | `crate::hilbert` | 幅度包络提取 |

### 4.2 外部依赖
| 依赖项 | crate | 用途 |
|--------|-------|------|
| `FftPlanner` | `rustfft` | FFT 计算 |
| `Complex` | `num-complex` | 复数运算 |
| `FrequencyBand` | `ruv-neural-core` | 频带定义 |
| `MultiChannelTimeSeries` | `ruv-neural-core` | 数据类型 |

### 4.3 调用方
| 调用方 | 路径 | 调用函数 |
|--------|------|----------|
| `pipeline.rs` | `ruv-neural-cli/src/commands/pipeline.rs` | `phase_locking_value` |
| `integration.rs` | `tests/integration.rs` | `compute_all_pairs`, `phase_locking_value` |
| `benchmarks.rs` | `benches/benchmarks.rs` | `compute_all_pairs` |

### 4.4 关键代码行

**FFT 规划器线程缓存** (行 20-22):
```rust
thread_local! {
    static FFT_PLANNER: RefCell<FftPlanner<f64>> = RefCell::new(FftPlanner::new());
}
```

**NaN/Inf 防护** (行 34-47):
```rust
pub fn contains_non_finite(data: &[f64]) -> bool {
    data.iter().any(|x| !x.is_finite())
}

pub fn validate_signal_finite(data: &[f64], label: &str) -> Result<(), String> {
    if contains_non_finite(data) {
        Err(format!("{label} contains NaN or infinite values"))
    } else {
        Ok(())
    }
}
```

**相干计算核心** (行 145-169):
```rust
(freq, coh.min(1.0))  // 限制相干值不超过 1.0
```

---

## 5. 依赖与外部交互

### 5.1 公共 API
```rust
// 单对连接性计算
pub fn phase_locking_value(signal_a: &[f64], signal_b: &[f64], sample_rate: f64, band: FrequencyBand) -> f64;
pub fn coherence(signal_a: &[f64], signal_b: &[f64], sample_rate: f64) -> Vec<(f64, f64)>;
pub fn imaginary_coherence(signal_a: &[f64], signal_b: &[f64], sample_rate: f64) -> Vec<(f64, f64)>;
pub fn amplitude_envelope_correlation(signal_a: &[f64], signal_b: &[f64], sample_rate: f64, band: FrequencyBand) -> f64;

// 全矩阵计算
pub fn compute_all_pairs(data: &MultiChannelTimeSeries, metric: ConnectivityMetric, band: FrequencyBand) -> Vec<Vec<f64>>;

// 工具函数
pub fn contains_non_finite(data: &[f64]) -> bool;
pub fn validate_signal_finite(data: &[f64], label: &str) -> Result<(), String>;
```

### 5.2 模块依赖图
```
connectivity.rs
    ├── filter::BandpassFilter
    ├── hilbert::hilbert_transform
    ├── hilbert::instantaneous_amplitude
    ├── rustfft::FftPlanner
    └── num_complex::Complex
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 影响 |
|------|------|------|
| FFT 规划器竞争 | `RefCell` 在并发访问时可能 panic | 多线程环境下崩溃 |
| 固定窗口大小 | Welch 方法使用固定 256 点窗口 | 不同采样率下频率分辨率不一致 |
| 无偏置校正 | PLV 估计在小样本时有偏 | 短信号 PLV 被高估 |
| 频谱泄漏 | 未使用零填充 | 频率估计精度受限 |

### 6.2 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 信号过短 (<4 点) | PLV/AEC 返回 0.0 |
| 零长度信号 | 相干函数返回空 Vec |
| 单一段落 | Welch 方法仍适用（num_segments=1）|
| NaN/Inf 输入 | 返回 0.0 或空结果 |

### 6.3 改进建议

#### 高优先级
1. **线程安全 FFT 规划器**: 使用 `Mutex` 或每线程独立规划器
   ```rust
   // 建议: 使用 once_cell 或 lazy_static 实现线程安全缓存
   static FFT_PLANNERS: Mutex<Vec<FftPlanner<f64>>> = Mutex::new(Vec::new());
   ```

2. **自适应窗口大小**: 根据采样率和所需频率分辨率调整窗口
   ```rust
   let window_size = ((sample_rate / freq_resolution) as usize).next_power_of_two();
   ```

3. **PLV 偏置校正**: 实现 debiasing 校正
   ```rust
   let debiased_plv = ((plv * plv * n as f64 - 1.0) / (n as f64 - 1.0)).sqrt().max(0.0);
   ```

#### 中优先级
4. **零填充**: FFT 前零填充至 2 的幂次，提高计算效率和频率精度
5. **多 taper 方法**: 实现 Thomson multitaper 替代 Welch 方法
6. **时变连接性**: 支持滑动窗口时变 PLV 计算

#### 低优先级
7. **GPU 加速**: 使用 CUDA/OpenCL 加速大规模连接矩阵计算
8. **稀疏矩阵优化**: 对稀疏连接图使用稀疏矩阵表示

### 6.4 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 瓶颈 |
|------|-----------|-----------|------|
| PLV (单对) | O(L log L) | O(L) | Hilbert 变换 (FFT) |
| Coherence | O((L/W) * W log W) | O(W) | FFT + 分段处理 |
| compute_all_pairs (PLV) | O(N * L log L + N^2 * L) | O(N * L) | N 较大时 N^2 项 |
| compute_all_pairs (AEC) | O(N * L log L + N^2 * L) | O(N * L) | 同上 |

*L = 信号长度, N = 通道数, W = 窗口大小*

### 6.5 测试覆盖

当前测试 (行 408-523):
- `plv_of_identical_signals_is_one`: 相同信号 PLV 测试
- `plv_of_unrelated_signals_is_low`: 无关信号 PLV 测试
- `coherence_of_identical_signals_is_one`: 相干测试
- `compute_all_pairs_returns_symmetric_matrix`: 矩阵对称性测试

**测试缺口**:
- 虚部相干无专门测试
- AEC 无专门测试
- NaN/Inf 处理测试缺失
- 性能回归测试缺失

---

## 7. 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 数学公式与代码对应清晰 |
| 可维护性 | ★★★★☆ | 预计算优化增加复杂度但必要 |
| 性能 | ★★★★☆ | 预计算优化良好，但 FFT 规划器非线程安全 |
| 健壮性 | ★★★★☆ | NaN/Inf 检查完善，但存在并发风险 |
| 测试覆盖 | ★★★☆☆ | 基本功能覆盖，部分算法未测试 |

---

*文档生成时间: 2026-04-05*
*分析器: executor=kimi; model=k2p5*
