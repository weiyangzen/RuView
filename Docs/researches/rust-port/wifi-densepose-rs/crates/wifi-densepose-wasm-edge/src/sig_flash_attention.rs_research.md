# sig_flash_attention.rs 深度研究文档

## 场景与职责

`sig_flash_attention.rs` 是 WiFi-DensePose WASM Edge 模块中的信号智能组件，实现了**基于 Flash Attention 机制的空间焦点估计**。该模块将子载波数据分组处理，通过注意力机制识别 CSI 信号中的空间聚焦区域（Fresnel 区域），用于检测人体活动的位置和范围。

### 核心应用场景

1. **空间焦点检测**：识别 WiFi 信号中最具活动性的空间区域
2. **人体位置估计**：通过注意力权重分布推断人体相对于设备的位置
3. **活动集中度分析**：通过熵值判断活动是集中（低熵）还是分散（高熵）
4. **多区域跟踪**：支持最多 8 个空间组（tiles）的并行跟踪

### 部署环境

- **目标平台**：ESP32-S3 微控制器（WASM3 解释器）
- **编译目标**：`wasm32-unknown-unknown`
- **性能预算**：Standard（< 5ms 每帧）

---

## 功能点目的

### 1. 分组注意力计算（Tiled Flash Attention）

将最多 32 个子载波分为 8 组（tiles），每组计算独立的注意力分数：

- **Query (Q)**：当前帧的组平均相位
- **Key (K)**：上一帧的组平均相位
- **Value (V)**：当前帧的组平均幅度

### 2. 注意力权重分布

通过 softmax 归一化得到每组的注意力权重，权重越高表示该区域活动性越强。

### 3. 熵值分析（Entropy Analysis）

计算注意力分布的熵值：
- **低熵**：注意力集中在少数组，表示活动聚焦
- **高熵**：注意力分散，表示多区域活动或噪声

### 4. 质心计算（Centroid）

计算注意力权重的加权质心，作为空间焦点的连续位置估计。

### 5. 事件输出

| 事件 ID | 名称 | 含义 |
|---------|------|------|
| 700 | ATTENTION_PEAK_SC | 注意力峰值所在组索引 |
| 701 | ATTENTION_SPREAD | 注意力分布熵值（EMA 平滑） |
| 702 | SPATIAL_FOCUS_ZONE | 空间焦点质心位置 |

---

## 具体技术实现

### 关键数据结构

```rust
/// Flash Attention 空间焦点估计器
pub struct FlashAttention {
    prev_group_phases: [f32; N_GROUPS],    // 上一帧各组相位（K）
    attention_weights: [f32; N_GROUPS],     // 注意力权重
    smoothed_entropy: f32,                  // EMA 平滑熵值
    initialized: bool,                      // 初始化标志
    frame_count: u32,                       // 帧计数
    last_peak: usize,                       // 最后峰值组索引
    last_centroid: f32,                     // 最后质心位置
}
```

### 核心算法流程

#### 1. 分组均值计算

```rust
// 将子载波分为 N_GROUPS 组，计算每组的平均相位和幅度
let subs_per = n_sc / N_GROUPS;
for g in 0..N_GROUPS {
    let start = g * subs_per;
    let end = if g == N_GROUPS - 1 { n_sc } else { start + subs_per };
    
    // 计算组内平均值
    let (mut ps, mut as_) = (0.0f32, 0.0f32);
    for i in start..end { 
        ps += phases[i]; 
        as_ += amplitudes[i]; 
    }
    q[g] = ps / count;  // Query
    v[g] = as_ / count; // Value
}
```

#### 2. 注意力分数计算

```rust
// Attention(Q, K, V) = softmax(Q * K / sqrt(d))
let scale = sqrtf(N_GROUPS as f32);
for g in 0..N_GROUPS { 
    scores[g] = q[g] * self.prev_group_phases[g] / scale; 
}
```

#### 3. 数值稳定 Softmax

```rust
// 减去最大值防止指数溢出
let mut max_s = scores[0];
for g in 1..N_GROUPS { if scores[g] > max_s { max_s = scores[g]; } }

// 计算指数和
let mut exp_sum = 0.0f32;
for g in 0..N_GROUPS {
    exp_s[g] = expf(scores[g] - max_s);
    exp_sum += exp_s[g];
}

// 归一化
for g in 0..N_GROUPS { 
    self.attention_weights[g] = exp_s[g] / exp_sum; 
}
```

#### 4. 熵值计算

```rust
// H = -sum(p * ln(p))
let mut entropy = 0.0f32;
for g in 0..N_GROUPS {
    let p = self.attention_weights[g];
    if p > LOG_EPSILON { entropy -= p * logf(p); }
}

// EMA 平滑
self.smoothed_entropy = ENTROPY_ALPHA * entropy + (1.0 - ENTROPY_ALPHA) * self.smoothed_entropy;
```

#### 5. 质心计算

```rust
// 加权质心 = sum(g * weight[g])
let mut centroid = 0.0f32;
for g in 0..N_GROUPS { 
    centroid += (g as f32) * self.attention_weights[g]; 
}
```

### 关键常量定义

| 常量 | 值 | 说明 |
|------|-----|------|
| N_GROUPS | 8 | 空间分组数 |
| MAX_SC | 32 | 最大子载波数 |
| ENTROPY_ALPHA | 0.15 | 熵值 EMA 平滑因子 |
| LOG_EPSILON | 1e-7 | 对数计算最小值（防 -inf） |
| MAX_ENTROPY | 2.079 | ln(8)，最大可能熵值 |

---

## 关键代码路径与文件引用

### 当前文件

- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/sig_flash_attention.rs`

### 依赖关系

#### 外部依赖

- `libm::{expf, logf, sqrtf}`：无标准库数学函数

#### 模块注册

在 `lib.rs` 中注册：
```rust
// Signal Intelligence (wdp-sig-*, event IDs 680-727)
pub mod sig_flash_attention;
```

事件类型定义在 `lib.rs` 的 `event_types` 模块：
```rust
// sig_flash_attention (700-702)
pub const ATTENTION_PEAK_SC: i32 = 700;
pub const ATTENTION_SPREAD: i32 = 701;
pub const SPATIAL_FOCUS_ZONE: i32 = 702;
```

### 调用路径

```
Host (ESP32) -> WASM3 Interpreter -> on_frame() -> 
    FlashAttention::process_frame(phases, amplitudes) -> 
        - Group mean calculation
        - Attention score computation
        - Softmax normalization
        - Entropy calculation
        - Centroid computation
        - Event emission
```

---

## 依赖与外部交互

### 输入接口

| 输入 | 类型 | 说明 |
|------|------|------|
| phases | `&[f32]` | 子载波相位数据 |
| amplitudes | `&[f32]` | 子载波幅度数据 |

### 输出接口

| 输出 | 类型 | 说明 |
|------|------|------|
| 返回值 | `&[(i32, f32)]` | 事件元组数组 |

### 事件输出格式

```rust
// 固定输出 3 个事件
[(700, 3.0),   // ATTENTION_PEAK_SC: 峰值在第 3 组
 (701, 0.45),  // ATTENTION_SPREAD: 熵值 0.45（较集中）
 (702, 2.8)]   // SPATIAL_FOCUS_ZONE: 质心位置 2.8
```

### 与 Host 的交互

该模块不直接调用 Host API，通过返回值传递事件。

---

## 风险、边界与改进建议

### 已知风险

1. **静态事件缓冲区（Unsafe 代码）**
   ```rust
   static mut EVENTS: [(i32, f32); 3] = [(0, 0.0); 3];
   ```
   - 与 `sig_coherence_gate.rs` 相同的问题
   - 依赖 WASM 单线程模型

2. **Softmax 数值稳定性**
   - 虽然使用了 max 减法技巧，但极端输入仍可能溢出
   - `expf` 在 ESP32 上计算开销较大

3. **初始化帧丢失**
   - 第一帧仅用于初始化，不输出任何事件
   - 实际应用需要至少 2 帧才能得到有效输出

4. **分组假设**
   - 假设子载波均匀分布，实际硬件可能非均匀
   - 8 组固定分组可能不适合所有场景

### 边界条件

| 边界 | 行为 |
|------|------|
| `phases.len() < N_GROUPS` | 返回空事件数组 |
| `phases.len() != amplitudes.len()` | 取最小长度处理 |
| 第一帧 | 仅初始化，不输出事件 |
| 所有权重相等 | 熵值 = ln(8) ≈ 2.079 |

### 改进建议

1. **自适应分组**
   - 根据子载波实际分布动态调整分组
   - 考虑使用非均匀分组（如低频区域更密集）

2. **多尺度注意力**
   - 实现分层注意力机制（粗粒度 + 细粒度）
   - 提高空间分辨率

3. **时序注意力**
   - 扩展 K 为历史多帧而不仅是上一帧
   - 捕捉时序依赖关系

4. **配置参数外部化**
   - N_GROUPS、ENTROPY_ALPHA 等改为运行时配置
   - 适应不同环境和应用需求

5. **性能优化**
   - 使用定点数替代浮点数（如果精度允许）
   - 预计算 sqrt(N_GROUPS)

### 性能特征

- **时间复杂度**：O(n_sc + N_GROUPS²) ≈ O(32 + 64) = O(1)
- **空间复杂度**：固定 ~200 字节
- **典型执行时间**：< 3ms（ESP32-S3 @ 240MHz）

### 与其他模块的关系

- **上游**：通常由主处理流程调用，接收预处理后的相位/幅度
- **下游**：
  - 可与 `sig_coherence_gate` 配合，低相干性时降低注意力权重可信度
  - 可与 `spt_pagerank_influence` 配合，识别人体间的空间关系
- **协同**：注意力峰值位置可作为 `spt_micro_hnsw` 的特征输入

### 算法变体对比

| 特性 | 本实现 | 标准 Transformer | 轻量级替代 |
|------|--------|------------------|------------|
| 复杂度 | O(n) | O(n²) | O(n) |
| 内存 | O(1) | O(n²) | O(1) |
| 多头 | 否 | 是 | 否 |
| 时序 | 1帧 | 多帧 | 1帧 |
| 适用场景 | 嵌入式实时 | 云端批处理 | 嵌入式实时 |
