# artifact.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/ruv-neural/ruv-neural-signal/src/artifact.rs`
- **大小**: 12,341 bytes
- **所属 crate**: `ruv-neural-signal`
- **模块角色**: 神经信号伪影检测与消除

---

## 1. 场景与职责

### 1.1 核心职责
`artifact.rs` 负责检测和消除神经记录中的常见生理和环境伪影，包括：
- **眼动伪影 (Eye Blinks)**: 大幅低频偏转（主要在前额通道）
- **肌电伪影 (Muscle Artifacts)**: 高频宽带功率爆发
- **心电伪影 (Cardiac Artifacts)**: QRS 复合波检测

### 1.2 应用场景
- MEG/OPM/EEG 信号预处理
- 实时神经信号质量控制
- 离线数据分析中的伪影标记
- 多通道时间序列数据清洗

### 1.3 在系统架构中的位置
```
传感器数据 → 预处理管道 → [artifact.rs 检测/消除] → 频谱分析 → 连接性分析
                                    ↑
                         被 preprocessing.rs 调用
```

---

## 2. 功能点目的

### 2.1 眼动伪影检测 (`detect_eye_blinks`)
**目的**: 识别由眨眼引起的低频大幅电压偏转

**检测原理**:
1. 使用 5Hz 低通滤波器分离慢变分量
2. 计算绝对信号值的均值和标准差
3. 阈值设为 `mean + 3*std`
4. 合并相邻检测区间（50ms 填充）

**参数**:
- 输入信号长度需 ≥ 0.2 秒采样点
- 检测范围: 1-5 Hz 慢变信号
- 幅度阈值: 背景信号的 5-10 倍

### 2.2 肌电伪影检测 (`detect_muscle_artifact`)
**目的**: 检测高频肌肉活动引起的宽带功率爆发

**检测原理**:
1. 30Hz 高通滤波器隔离肌肉活动
2. 50ms 滑动窗口计算 RMS
3. RMS 阈值设为 `mean + 3*std`
4. 25ms 填充合并相邻区间

**参数**:
- 输入信号长度需 ≥ 0.1 秒采样点
- 检测频率: >30 Hz 高频成分

### 2.3 心电伪影检测 (`detect_cardiac`)
**目的**: 检测 QRS 复合波（简化版 Pan-Tompkins 算法）

**检测原理**:
1. 5-15 Hz 带通滤波隔离 QRS 复合波
2. 微分 + 平方运算增强 R 波峰值
3. 150ms 移动窗口积分平滑
4. 阈值检测 + 200ms 不应期避免重复检测

**参数**:
- 输入信号长度需 ≥ 0.5 秒采样点
- 阈值: `mean + 0.5*std`（针对周期性心电信号优化）

### 2.4 伪影消除 (`reject_artifacts`)
**目的**: 通过线性插值替换伪影区间数据

**实现方式**:
- 对每个伪影区间，使用区间前后边界值进行线性插值
- 支持多通道批量处理
- 保持原始 `MultiChannelTimeSeries` 元数据

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// 伪影区间表示: (起始采样点, 结束采样点)
Vec<(usize, usize)>

// 输入/输出数据类型
ruv_neural_core::signal::MultiChannelTimeSeries
```

### 3.2 核心算法流程

#### 眼动检测流程
```
signal → LowpassFilter(5Hz) → |signal| → mean/std → threshold → 
contiguous detection → padding(50ms) → merge_ranges → Vec<(start, end)>
```

#### 肌电检测流程
```
signal → HighpassFilter(30Hz) → sliding_window_RMS(50ms) → 
mean/std → threshold → contiguous detection → padding(25ms) → merge_ranges
```

#### 心电检测流程
```
signal → BandpassFilter(5-15Hz) → differentiate → square → 
moving_window_integration(150ms) → threshold → peak_detection_with_refractory(200ms)
```

### 3.3 区间合并算法 (`merge_ranges_with_padding`)

```rust
fn merge_ranges_with_padding(
    ranges: &[(usize, usize)],
    pad: usize,
    max_len: usize,
) -> Vec<(usize, usize)>
```

**逻辑**:
1. 对每个区间添加两侧填充: `(s.saturating_sub(pad), (e + pad).min(max_len))`
2. 排序后合并重叠区间
3. 时间复杂度: O(n log n)（排序主导）

### 3.4 线性插值实现

```rust
// 伪影区间内第 i 个点的插值
let frac = (i - start + 1) as f64 / (span + 1.0);
channel[i] = val_before * (1.0 - frac) + val_after * frac;
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖
| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `LowpassFilter` | `crate::filter` | 眼动检测滤波 |
| `HighpassFilter` | `crate::filter` | 肌电检测滤波 |
| `BandpassFilter` | `crate::filter` | 心电检测滤波 |
| `MultiChannelTimeSeries` | `ruv_neural_core::signal` | 数据类型 |

### 4.2 调用方
| 调用方 | 路径 | 调用函数 |
|--------|------|----------|
| `PreprocessingPipeline` | `src/preprocessing.rs` | `detect_eye_blinks`, `detect_muscle_artifact`, `reject_artifacts` |

### 4.3 关键代码行

**检测阈值计算** (行 40-50):
```rust
let mean = abs_signal.iter().sum::<f64>() / abs_signal.len() as f64;
let variance = abs_signal.iter().map(|x| (x - mean).powi(2)).sum::<f64>() / abs_signal.len() as f64;
let std_dev = variance.sqrt();
let threshold = mean + 3.0 * std_dev;
```

**RMS 滑动窗口** (行 100-111):
```rust
let mut sum_sq = 0.0;
for i in 0..n {
    sum_sq += filtered[i] * filtered[i];
    if i >= window_len {
        sum_sq -= filtered[i - window_len] * filtered[i - window_len];
    }
    let count = (i + 1).min(window_len);
    rms_signal[i] = (sum_sq / count as f64).sqrt();
}
```

**Pan-Tompkins 简化版** (行 163-185):
```rust
// Differentiate
for i in 1..n { diff[i] = filtered[i] - filtered[i - 1]; }
// Square
let squared: Vec<f64> = diff.iter().map(|x| x * x).collect();
// Moving window integration
for i in 0..n {
    sum += squared[i];
    if i >= win_len { sum -= squared[i - win_len]; }
    integrated[i] = sum / win_len.min(i + 1) as f64;
}
```

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖
| crate | 用途 |
|-------|------|
| `ruv-neural-core` | `MultiChannelTimeSeries` 数据类型 |

### 5.2 模块内依赖关系
```
artifact.rs
    ├── filter::LowpassFilter
    ├── filter::HighpassFilter
    └── filter::BandpassFilter
```

### 5.3 公共 API
```rust
pub fn detect_eye_blinks(signal: &[f64], sample_rate: f64) -> Vec<(usize, usize)>;
pub fn detect_muscle_artifact(signal: &[f64], sample_rate: f64) -> Vec<(usize, usize)>;
pub fn detect_cardiac(signal: &[f64], sample_rate: f64) -> Vec<usize>;
pub fn reject_artifacts(
    data: &MultiChannelTimeSeries,
    artifact_ranges: &[(usize, usize)],
) -> MultiChannelTimeSeries;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 影响 |
|------|------|------|
| 阈值敏感性 | 固定 3-sigma 阈值可能不适应所有信号质量 | 可能漏检或误检 |
| 心电检测简化 | 未实现完整的 Pan-Tompkins 算法 | 复杂心电信号检测率下降 |
| 插值边界处理 | 伪影在信号起始/结束时的边界值设为 0.0 | 可能引入不连续性 |
| 无通道特异性 | 所有通道使用相同检测参数 | 不同通道特性差异未考虑 |

### 6.2 边界条件

| 边界条件 | 处理方式 |
|----------|----------|
| 信号过短 | 眼动: <0.2s 返回空；肌电: <0.1s 返回空；心电: <0.5s 返回空 |
| 空信号 | `reject_artifacts` 会正常处理（无伪影区间时返回克隆） |
| 重叠区间 | 通过 `merge_ranges_with_padding` 自动合并 |
| 越界访问 | 使用 `saturating_sub` 和 `min(max_len)` 保护 |

### 6.3 改进建议

#### 高优先级
1. **自适应阈值**: 根据信号信噪比动态调整检测阈值
   ```rust
   // 建议实现
   fn adaptive_threshold(signal: &[f64], base_sigma: f64) -> f64 {
       let snr = estimate_snr(signal);
       base_sigma * (1.0 + 1.0 / snr.max(1.0))
   }
   ```

2. **通道特异性参数**: 允许为不同通道配置不同检测参数
   ```rust
   pub struct ArtifactDetector {
       channel_params: Vec<ChannelParams>,
   }
   ```

#### 中优先级
3. **完整 Pan-Tompkins**: 实现带自适应阈值的心电检测
4. **插值方法可选**: 支持样条插值、样条插值等替代线性插值
5. **伪影类型分类**: 返回检测到的伪影类型信息

#### 低优先级
6. **并行处理**: 多通道并行检测（当前是顺序处理）
7. **实时流处理**: 支持滑动窗口增量检测

### 6.4 测试覆盖

当前测试 (行 304-391):
- `detect_eye_blinks_finds_large_deflections`: 眼动检测功能测试
- `reject_artifacts_interpolates_correctly`: 插值准确性测试
- `detect_cardiac_finds_periodic_peaks`: 心电检测功能测试

**测试缺口**:
- 肌电检测无专门测试
- 边界条件测试不完整
- 多通道处理测试缺失
- 性能基准测试缺失

---

## 7. 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★☆ | 文档完善，算法步骤清晰 |
| 可维护性 | ★★★★☆ | 模块化设计，职责单一 |
| 性能 | ★★★☆☆ | 无 SIMD 优化，可并行化 |
| 健壮性 | ★★★★☆ | 边界检查完善，但阈值固定 |
| 测试覆盖 | ★★★☆☆ | 基本功能覆盖，边界测试不足 |

---

*文档生成时间: 2026-04-05*
*分析器: executor=kimi; model=k2p5*
