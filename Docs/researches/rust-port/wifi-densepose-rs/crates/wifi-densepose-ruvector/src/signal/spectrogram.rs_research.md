# spectrogram.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位与上下文

`spectrogram.rs` 是 `wifi-densepose-ruvector` crate 中 `signal` 模块的关键组件，实现了 **ADR-017** 架构中的第2个集成点（频谱图门控）。该文件负责应用注意力-最小割门控操作来抑制噪声帧并增强身体运动时段的信号。

**在系统架构中的位置：**
```
原始频谱图 → [spectrogram.rs:gate_spectrogram] → 门控频谱图 → 下游特征提取
```

### 1.2 核心职责

1. **噪声抑制**：通过注意力机制识别并抑制噪声帧
2. **运动增强**：增强与身体运动相关的时频区域
3. **自注意力门控**：使用Q=K=V的自注意力结构，将频谱图本身作为查询、键和值

### 1.3 解决的问题

- **时变噪声**：CSI数据中的噪声不是静态的，传统滤波难以处理
- **运动检测**：需要识别哪些时间段包含有效的身体运动信息
- **频谱图质量**：提高输入到神经网络的数据质量

---

## 2. 功能点目的

### 2.1 主要功能

| 功能 | 目的 | 输入 | 输出 |
|------|------|------|------|
| `gate_spectrogram` | 应用注意力-最小割门控 | 平坦频谱图、维度参数、阈值 | 门控后的频谱图 |

### 2.2 算法原理

**注意力-最小割门控（Attention-Mincut Gating）：**

将频谱图视为时序数据，其中：
- **特征维度（d）**：频率分箱数 `n_freq`
- **序列长度（seq_len）**：时间帧数 `n_time`
- **自注意力**：Query = Key = Value = 频谱图本身

**最小割阈值（lambda）：**
- 控制门控强度
- `0.1` = 轻度门控（保留更多信息）
- `0.5` = 激进門控（更强噪声抑制）

**时序滞后（tau）：**
- 固定值2，提供时序平滑
- 防止帧级别的抖动

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
// 输入
spectrogram: &[f32]    // 行优先平坦数组 [n_freq * n_time]
n_freq: usize         // 频率分箱数（特征维度）
n_time: usize         // 时间帧数（序列长度）
lambda: f32           // 最小割阈值

// 输出
Vec<f32>              // 门控后的频谱图，长度相同
```

### 3.2 核心算法流程

```rust
pub fn gate_spectrogram(
    spectrogram: &[f32],
    n_freq: usize,
    n_time: usize,
    lambda: f32,
) -> Vec<f32> {
    // 调用ruvector-attn-mincut的attn_mincut函数
    let out = attn_mincut(
        spectrogram,  // q: query
        spectrogram,  // k: key
        spectrogram,  // v: value
        n_freq,       // d: feature dimension
        n_time,       // seq_len: sequence length
        lambda,       // lambda: min-cut threshold
        2,            // tau: temporal hysteresis window
        1e-7_f32,     // eps: numerical epsilon
    );
    out.output
}
```

### 3.3 外部依赖详解

**ruvector-attn-mincut crate (v2.0.4):**

```rust
use ruvector_attn_mincut::attn_mincut;
```

| 组件 | 用途 | 参数 |
|------|------|------|
| `attn_mincut` | 注意力-最小割操作 | q, k, v, d, seq_len, lambda, tau, eps |

**attn_mincut函数签名：**
```rust
pub fn attn_mincut(
    q: &[f32],      // query向量
    k: &[f32],      // key向量
    v: &[f32],      // value向量
    d: usize,       // 特征维度
    seq_len: usize, // 序列长度
    lambda: f32,    // 最小割阈值
    tau: usize,     // 时序滞后窗口
    eps: f32,       // 数值epsilon
) -> AttnMincutOutput;

pub struct AttnMincutOutput {
    pub output: Vec<f32>,  // 门控后的输出
}
```

### 3.4 关键代码路径

```
调用链：
  外部调用者
    ↓
  gate_spectrogram(spectrogram, n_freq, n_time, lambda)
    ↓
  attn_mincut(
      q=spectrogram, k=spectrogram, v=spectrogram,
      d=n_freq, seq_len=n_time,
      lambda=lambda, tau=2, eps=1e-7
  )
    ↓
  AttnMincutOutput.output
```

---

## 4. 关键代码路径与文件引用

### 4.1 当前文件

**文件路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/spectrogram.rs`

**关键行号：**
- 行 1-6: 模块文档注释
- 行 8: `attn_mincut`导入
- 行 10-36: `gate_spectrogram`函数定义
- 行 24-35: `attn_mincut`调用（核心逻辑）
- 行 25-27: Q=K=V自注意力设置
- 行 28-33: 参数传递

### 4.2 调用方文件

| 文件 | 用途 | 调用方式 |
|------|------|----------|
| `wifi-densepose-signal/src/spectrogram.rs` | 完整频谱图处理 | 直接调用 `gate_spectrogram` |

**调用示例**（来自`wifi-densepose-signal/src/spectrogram.rs` 行182-207）：
```rust
pub fn gate_spectrogram(
    spectrogram: &[f32],
    n_freq: usize,
    n_time: usize,
    lambda: f32,
) -> Vec<f32> {
    debug_assert_eq!(spectrogram.len(), n_freq * n_time);
    
    if n_freq == 0 || n_time == 0 {
        return spectrogram.to_vec();
    }

    let result = attn_mincut(
        spectrogram, spectrogram, spectrogram,
        n_freq, n_time,
        lambda, 2, 1e-7_f32,
    );
    result.output
}
```

### 4.3 模块导出

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-ruvector/src/signal/mod.rs`

```rust
pub use spectrogram::gate_spectrogram;
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```toml
# Cargo.toml
[dependencies]
ruvector-attn-mincut = { workspace = true }  # v2.0.4
```

### 5.2 依赖关系图

```
spectrogram.rs
├── ruvector-attn-mincut (workspace)
│   └── attn_mincut函数
└── std
    └── Vec（输出类型）
```

### 5.3 与上游模块的交互

**输入来源：**
1. **频谱图数据**：来自STFT计算或其他时频分析
2. **维度参数**：由频谱图生成过程确定
3. **阈值lambda**：由应用配置或自适应算法确定

**数据流：**
```
CSI时序数据 → STFT变换 → 频谱图 → spectrogram.rs（门控） → 门控频谱图
                                                    ↑
                                            lambda阈值配置
```

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| 维度不匹配 | 高 | n_freq * n_time != spectrogram.len() | 调用方需确保一致性 |
| 空输入 | 中 | n_freq=0或n_time=0时行为未定义 | 当前直接传递，依赖底层处理 |
| 阈值选择 | 中 | lambda过大可能过度平滑 | 提供默认值和调优指南 |
| 数值稳定性 | 低 | eps=1e-7可能不足 | 固定值，通常足够 |

### 6.2 边界条件

**当前处理：**
- 无显式边界检查
- 依赖`attn_mincut`内部处理

**建议添加的边界：**
```rust
// 建议添加
if spectrogram.len() != n_freq * n_time {
    panic!("spectrogram length must equal n_freq * n_time");
}
if n_freq == 0 || n_time == 0 {
    return vec![];
}
```

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增加输入验证**
```rust
pub fn gate_spectrogram(
    spectrogram: &[f32],
    n_freq: usize,
    n_time: usize,
    lambda: f32,
) -> Vec<f32> {
    assert_eq!(
        spectrogram.len(),
        n_freq * n_time,
        "spectrogram length mismatch"
    );
    // ... 原有逻辑
}
```

2. **添加调试日志**
```rust
#[cfg(debug_assertions)]
eprintln!("gate_spectrogram: n_freq={}, n_time={}, lambda={}", n_freq, n_time, lambda);
```

#### 6.3.2 中期改进

1. **配置结构体**
```rust
pub struct GateConfig {
    pub lambda: f32,      // 门控强度
    pub tau: usize,       // 时序滞后（默认2）
    pub eps: f32,         // 数值epsilon（默认1e-7）
}

impl Default for GateConfig {
    fn default() -> Self {
        Self { lambda: 0.1, tau: 2, eps: 1e-7 }
    }
}
```

2. **自适应阈值**
   - 根据频谱图统计特性自动选择lambda
   - 基于噪声水平估计

3. **批量处理**
   - 支持多个频谱图的门控
   - 利用SIMD并行化

#### 6.3.3 长期改进

1. **可学习的门控**
   - 用神经网络替代固定阈值
   - 端到端训练门控参数

2. **多尺度门控**
   - 在不同时间尺度上应用门控
   - 捕获短动作和长动作

### 6.4 测试覆盖分析

**现有测试**（行38-64）：
- `gate_spectrogram_output_length`: 验证输出长度
- `gate_spectrogram_aggressive_lambda`: 验证激进阈值处理

**建议补充测试：**
1. 输入维度不匹配的处理
2. 零维度输入的处理
3. 不同lambda值的对比测试
4. 数值稳定性测试（极端值）
5. 与参考实现的对比

### 6.5 与参考实现的差异

与`wifi-densepose-signal/src/spectrogram.rs`的差异：

| 方面 | ruvector版本 | signal版本 |
|------|-------------|-----------|
| 空检查 | 无 | 有（返回原数组拷贝） |
| debug_assert | 无 | 有 |
| 注释 | 简洁 | 更详细 |

**建议：** 考虑统一两个实现，或明确各自的适用场景。

---

## 7. 相关ADR与文档

- **ADR-017**: RuVector v2.0.4 Integration — 定义了7个集成点，本文件实现第2点

---

## 8. 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.3.0 | 当前 | 初始实现，基于ruvector-attn-mincut v2.0.4 |
