# virtual_aug.rs 深度研究文档

> **研究目标**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/virtual_aug.rs`  
> **研究范围**: 代码、配置、测试、调用依赖链  
> **执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`virtual_aug.rs` 是 **MERIDIAN 架构 (ADR-027 Phase 4)** 的核心组件，专门负责**虚拟域增强 (Virtual Domain Augmentation)**。该模块通过生成合成"虚拟域"来模拟不同的物理 WiFi 环境，并将域特定的变换应用于 CSI (Channel State Information) 幅度帧，用于对抗训练循环。

### 1.2 解决的问题

在 WiFi 人体姿态估计任务中，模型面临严重的**域迁移 (Domain Shift)** 问题：
- 不同房间尺寸导致信号路径损耗差异
- 墙壁反射系数变化影响多径效应
- 家具/障碍物分布改变信号散射模式
- 不同硬件引入的噪声特征差异

传统数据增强无法有效模拟这些物理环境变化。`virtual_aug.rs` 通过参数化的物理模型生成无限多样化的训练域，提升模型的跨环境泛化能力。

### 1.3 架构位置

```
MERIDIAN 训练流水线 (ADR-027)
├── Phase 1: 基础训练 (trainer.rs)
├── Phase 2: 域分解 (domain.rs) ← GradientReversalLayer, DomainFactorizer
├── Phase 3: 几何编码 (geometry.rs) ← FourierPositionalEncoding, FiLM
├── Phase 4: 虚拟域增强 (virtual_aug.rs) ← 【本模块】
├── Phase 5: 快速适应 (rapid_adapt.rs) ← LoRA 微调
└── Phase 6: 跨域评估 (eval.rs) ← CrossDomainEvaluator
```

### 1.4 核心职责

1. **虚拟域采样**: 从配置的参数范围中随机生成虚拟环境描述 (`VirtualDomain`)
2. **CSI 帧变换**: 对输入 CSI 幅度帧应用四级物理变换
3. **批量增强**: 为训练批次生成多域变体，支持对抗训练
4. **确定性随机**: 使用 Xorshift64 PRNG 保证可复现性

---

## 2. 功能点目的

### 2.1 功能点清单

| 功能点 | 目的 | 对应结构/函数 |
|--------|------|--------------|
| PRNG 实现 | 提供轻量级、确定性、跨平台一致的随机数生成 | `Xorshift64` |
| 虚拟域描述 | 封装物理环境参数 | `VirtualDomain` |
| 域生成器 | 按配置范围采样新域 | `VirtualDomainAugmentor::generate_domain` |
| 帧增强 | 应用四级物理变换到 CSI 帧 | `VirtualDomainAugmentor::augment_frame` |
| 批量增强 | 为训练批次生成多域变体 | `VirtualDomainAugmentor::augment_batch` |

### 2.2 四级物理变换详解

`augment_frame` 函数实现的四级变换链：

```rust
// 1. 房间尺度振幅衰减 (Room-scale amplitude attenuation)
let scaled = if domain.room_scale.abs() < 1e-10 { val } else { val / domain.room_scale };

// 2. 反射系数调制 (Per-subcarrier reflection modulation)
let refl = domain.reflection_coeff + (1.0 - domain.reflection_coeff) * (PI * k_f / n_f).cos();
let modulated = scaled * refl;

// 3. 虚拟散射体正弦干扰 (Virtual scatterer sinusoidal interference)
let mut scatter = 0.0_f32;
for s in 0..domain.n_scatterers {
    scatter += 0.05 * (2.0 * PI * (s as f32 + 1.0) * k_f / n_f).sin();
}

// 4. 加性高斯噪声 (Additive Gaussian noise)
out.push(modulated + scatter + noise_rng.next_gaussian() * domain.noise_std);
```

#### 变换 1: 房间尺度衰减
- **物理意义**: 模拟不同房间尺寸导致的信号路径损耗
- `room_scale < 1`: 小房间，信号更强 (除以较小数 → 放大)
- `room_scale > 1`: 大房间，信号更弱 (除以较大数 → 缩小)
- **保护机制**: 防止除以零的边界检查

#### 变换 2: 反射系数调制
- **物理意义**: 模拟墙壁/表面反射对子载波的影响
- `reflection_coeff`: 基础反射系数 (0.3-0.9)
- 余弦调制: 不同子载波频率经历不同的多径干涉模式
- **数学形式**: `refl(k) = coeff + (1-coeff) * cos(π*k/N)`

#### 变换 3: 散射体干扰
- **物理意义**: 模拟家具/障碍物引起的信号散射
- `n_scatterers`: 虚拟散射体数量 (0-5)
- 每个散射体贡献正弦扰动，频率与索引相关
- **幅度**: 固定 0.05 振幅，确保扰动不会淹没信号

#### 变换 4: 高斯噪声
- **物理意义**: 模拟硬件热噪声和量化误差
- 使用 Box-Muller 变换生成标准正态分布
- `noise_std`: 噪声标准差 (0.01-0.1)
- **独立 RNG**: 使用基于 domain_id 的种子，确保同一域内噪声一致

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 Xorshift64 PRNG

```rust
pub struct Xorshift64 {
    state: u64,
}
```

- **算法**: Xorshift64* 变体 (Marsaglia, 2003)
- **周期**: 2^64 - 1
- **特性**: 
  - 零内存分配
  - 单周期执行 (4 次 XOR + 移位)
  - 种子 0 自动替换为固定非零值 `0x853c49e6748fea9b`

**关键方法实现**:

```rust
#[inline]
pub fn next_u64(&mut self) -> u64 {
    self.state ^= self.state << 13;
    self.state ^= self.state >> 7;
    self.state ^= self.state << 17;
    self.state
}

#[inline]
pub fn next_f32(&mut self) -> f32 {
    (self.next_u64() >> 40) as f32 / (1u64 << 24) as f32
}
```

- `next_f32`: 使用 24 位精度 (匹配 f32 尾数)，范围 `[0, 1)`
- `next_gaussian`: Box-Muller 变换生成标准正态分布

#### 3.1.2 VirtualDomain

```rust
pub struct VirtualDomain {
    pub room_scale: f32,        // 房间尺度 (0.5-2.0)
    pub reflection_coeff: f32,  // 反射系数 (0.3-0.9)
    pub n_scatterers: usize,    // 散射体数量 (0-5)
    pub noise_std: f32,         // 噪声标准差 (0.01-0.1)
    pub domain_id: u32,         // 域分类器标签
}
```

`domain_id` 用于对抗训练中的域分类器监督信号。

#### 3.1.3 VirtualDomainAugmentor

```rust
pub struct VirtualDomainAugmentor {
    pub room_scale_range: (f32, f32),      // (0.5, 2.0)
    pub reflection_coeff_range: (f32, f32), // (0.3, 0.9)
    pub n_virtual_scatterers: (usize, usize), // (0, 5)
    pub noise_std_range: (f32, f32),       // (0.01, 0.1)
    next_domain_id: u32,                   // 自增域 ID
}
```

### 3.2 关键流程

#### 3.2.1 域生成流程

```rust
pub fn generate_domain(&mut self, rng: &mut Xorshift64) -> VirtualDomain {
    let id = self.next_domain_id;
    self.next_domain_id = self.next_domain_id.wrapping_add(1);
    VirtualDomain {
        room_scale: rng.next_f32_range(self.room_scale_range.0, self.room_scale_range.1),
        reflection_coeff: rng.next_f32_range(self.reflection_coeff_range.0, self.reflection_coeff_range.1),
        n_scatterers: rng.next_usize_range(self.n_virtual_scatterers.0, self.n_virtual_scatterers.1),
        noise_std: rng.next_f32_range(self.noise_std_range.0, self.noise_std_range.1),
        domain_id: id,
    }
}
```

- 所有参数均匀采样自配置范围
- `domain_id` 顺序分配，用于域分类器训练

#### 3.2.2 帧增强流程

```rust
pub fn augment_frame(&self, frame: &[f32], domain: &VirtualDomain) -> Vec<f32> {
    let n = frame.len();
    let n_f = n as f32;
    // 独立 RNG，基于 domain_id 种子
    let mut noise_rng = Xorshift64::new(
        (domain.domain_id as u64).wrapping_mul(0x9E3779B97F4A7C15).wrapping_add(1),
    );
    let mut out = Vec::with_capacity(n);
    
    for (k, &val) in frame.iter().enumerate() {
        let k_f = k as f32;
        // 四级变换...
        out.push(modulated + scatter + noise_rng.next_gaussian() * domain.noise_std);
    }
    out
}
```

**关键设计**: 噪声使用独立 RNG，确保同一域的相同样本产生一致的噪声模式，但不同域之间噪声独立。

#### 3.2.3 批量增强流程

```rust
pub fn augment_batch(
    &mut self, batch: &[Vec<f32>], k: usize, rng: &mut Xorshift64,
) -> Vec<(Vec<f32>, u32)> {
    let mut results = Vec::with_capacity(batch.len() * k);
    for frame in batch {
        for _ in 0..k {
            let domain = self.generate_domain(rng);
            let augmented = self.augment_frame(frame, &domain);
            results.push((augmented, domain.domain_id));
        }
    }
    results
}
```

- 为每个输入帧生成 `k` 个虚拟域变体
- 返回 `(增强帧, 域ID)` 元组，用于域分类器监督
- 输出总数: `batch.len() * k`

### 3.3 默认配置参数

```rust
impl Default for VirtualDomainAugmentor {
    fn default() -> Self {
        Self {
            room_scale_range: (0.5, 2.0),      // 房间尺寸变化 2x
            reflection_coeff_range: (0.3, 0.9), // 吸声到高反射
            n_virtual_scatterers: (0, 5),       // 0-5 个散射体
            noise_std_range: (0.01, 0.1),       // 1%-10% 噪声水平
            next_domain_id: 0,
        }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/virtual_aug.rs
├── 模块文档 (lines 1-17)
├── Xorshift64 PRNG (lines 21-70)
│   ├── new (seed 处理)
│   ├── next_u64 (核心算法)
│   ├── next_f32 (单位均匀分布)
│   ├── next_f32_range (范围均匀分布)
│   ├── next_usize_range (整数范围)
│   └── next_gaussian (Box-Muller)
├── VirtualDomain 结构 (lines 72-89)
├── VirtualDomainAugmentor (lines 91-185)
│   ├── Default 实现 (lines 113-123)
│   ├── generate_domain (lines 126-137)
│   ├── augment_frame (lines 139-167)
│   └── augment_batch (lines 169-184)
└── 测试模块 (lines 187-297)
```

### 4.2 调用关系

#### 4.2.1 被调用方 (谁使用 virtual_aug)

| 调用方 | 文件 | 用途 |
|--------|------|------|
| `lib.rs` | `src/lib.rs:88` | 公开重导出 `VirtualDomainAugmentor` |

当前模块通过 `lib.rs` 的 `pub use virtual_aug::VirtualDomainAugmentor;` 对外暴露，是 MERIDIAN 架构的公共 API 一部分。

#### 4.2.2 调用依赖 (virtual_aug 依赖谁)

| 依赖 | 类型 | 用途 |
|------|------|------|
| `std::f32::consts::PI` | 标准库 | 三角函数计算 |

模块设计为**零外部依赖** (除标准库外)，可在 `no_std` 环境轻松适配。

### 4.3 跨模块集成路径

```
训练流水线集成 (概念性)
├── trainer.rs
│   └── 训练循环
│       └── 数据加载
│           └── dataset.rs
│               └── CsiSample (amplitude: Array4<f32>)
│                   └── 【展平为帧】
│                       └── virtual_aug.rs
│                           ├── generate_domain (采样虚拟域)
│                           └── augment_frame (应用变换)
│                               └── 【增强后数据】
│                                   └── domain.rs
│                                       ├── DomainFactorizer::factorize
│                                       └── DomainClassifier::classify
│                                           └── 对抗训练损失
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```rust
use std::f32::consts::PI;
```

**唯一导入**: 标准库中的 π 常量，用于三角函数计算。

### 5.2 隐式依赖

| 依赖类型 | 说明 |
|----------|------|
| 调用方提供 | CSI 幅度帧 (`&[f32]`) |
| 调用方提供 | PRNG 实例 (`&mut Xorshift64`) |
| 返回数据 | 增强帧 + 域 ID |

### 5.3 与 MERIDIAN 其他阶段的交互

#### 与 domain.rs 的协同

```rust
// domain.rs 中的对抗训练
let (h_pose, h_env) = domain_factorizer.factorize(&body_part_features);
let domain_logits = domain_classifier.classify(&h_pose);
// domain_logits 与 virtual_aug 生成的 domain_id 计算域分类损失
```

`virtual_aug` 生成的 `domain_id` 作为域分类器的监督标签，与 `domain.rs` 中 `DomainClassifier` 的输出计算交叉熵损失。

#### 与 rapid_adapt.rs 的协同

```rust
// rapid_adapt.rs 中的快速适应
pub fn adapt(&self) -> Result<AdaptationResult, AdaptError> {
    // 使用增强后的数据适应新环境
}
```

虚拟域增强产生的多样化数据为快速适应模块提供了更好的初始化基础。

### 5.4 Cargo.toml 配置

```toml
[package]
name = "wifi-densepose-train"
version = "0.3.0"

[features]
default = []
tch-backend = ["tch"]

[dependencies]
# virtual_aug.rs 仅依赖标准库
# 无额外依赖
```

模块可在**无 `tch-backend` 特性**的情况下编译和运行，支持纯 CPU/嵌入式环境。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 数值稳定性

| 风险点 | 位置 | 缓解措施 |
|--------|------|----------|
| 除以零 | `augment_frame` line 153 | `if domain.room_scale.abs() < 1e-10` 检查 |
| 对数零 | `next_gaussian` line 66 | `.max(1e-10)` 保护 |
| 浮点溢出 | Box-Muller 变换 | 输入限制在 `[0, 1)` |

#### 6.1.2 确定性风险

- **种子 0 处理**: 自动替换为 `0x853c49e6748fea9b`，避免全零状态
- **wrapping_add**: `next_domain_id` 使用 wrapping 加法防止溢出 panic
- **跨平台一致性**: Xorshift 算法保证相同种子产生相同序列

### 6.2 边界条件

| 边界条件 | 行为 | 测试覆盖 |
|----------|------|----------|
| 空帧 (`&[]`) | 返回空 Vec | `augment_frame_empty_and_batch_k_zero` |
| `k=0` 批量增强 | 返回空 Vec | `augment_frame_empty_and_batch_k_zero` |
| `room_scale=0` | 跳过缩放 (identity) | 隐式通过边界检查 |
| `noise_std=0` | 无噪声添加 | `augment_frame_identity_domain_approx_input` |
| `n_scatterers=0` | 无散射干扰 | 同上 |
| 单元素帧 | 正常处理 | 未显式测试 |

### 6.3 测试覆盖分析

```rust
#[cfg(test)]
mod tests {
    // 域生成测试
    fn domain_within_configured_ranges()      // 100 次采样验证范围
    fn domain_ids_are_sequential()            // ID 顺序分配
    
    // 帧增强测试
    fn augment_frame_preserves_length()       // 输出长度不变
    fn augment_frame_identity_domain_approx_input() // identity 域近似输入
    
    // 批量增强测试
    fn augment_batch_produces_correct_count() // 输出数量 = batch * k
    
    // 确定性测试
    fn different_seeds_produce_different_augmentations()
    fn deterministic_same_seed_same_output()  // 相同种子相同输出
    
    // PRNG 测试
    fn xorshift64_deterministic()
    fn xorshift64_f32_in_unit_interval()      // 1000 次采样验证范围
    
    // 边界测试
    fn augment_frame_empty_and_batch_k_zero()
}
```

**测试覆盖率**: 9 个测试用例，覆盖主要功能路径。

### 6.4 改进建议

#### 6.4.1 高优先级

1. **参数外部化配置**
   ```rust
   // 建议: 从 TrainingConfig 读取范围
   impl VirtualDomainAugmentor {
       pub fn from_config(config: &TrainingConfig) -> Self { ... }
   }
   ```
   当前硬编码默认值，应支持配置文件覆盖。

2. **增强强度调度**
   ```rust
   pub struct AdversarialSchedule { ... } // 已存在于 domain.rs
   ```
   参考 `AdversarialSchedule` 实现增强强度随训练退火。

3. **GPU 张量支持**
   ```rust
   #[cfg(feature = "tch-backend")]
   pub fn augment_tensor(&self, tensor: &Tensor, domain: &VirtualDomain) -> Tensor { ... }
   ```
   当前仅支持 `Vec<f32>`，应添加 `tch::Tensor` 支持避免 CPU-GPU 往返。

#### 6.4.2 中优先级

4. **更复杂的散射模型**
   - 当前: 固定振幅 0.05 的正弦扰动
   - 建议: 基于物理的射线追踪近似，支持散射体位置参数

5. **频域增强**
   - 当前: 仅在时/空域操作
   - 建议: 添加子载波间相位扰动模拟频率选择性衰落

6. **域相似性度量**
   ```rust
   impl VirtualDomain {
       pub fn distance(&self, other: &Self) -> f32 { ... }
   }
   ```
   支持基于距离的域采样策略。

#### 6.4.3 低优先级

7. **向量化优化**
   - 当前: 逐元素循环
   - 建议: 使用 SIMD 加速 (如 `std::simd` 或 `packed_simd`)

8. **异步/并行增强**
   ```rust
   pub async fn augment_batch_parallel(...) -> Vec<(Vec<f32>, u32)>
   ```

### 6.5 与原始 Python 实现的对比

根据 `wifi_densepose/` 目录的原始 Python 实现参考：

| 特性 | Python (原始) | Rust (当前) |
|------|---------------|-------------|
| PRNG | NumPy RandomState | Xorshift64 |
| 增强类型 | 简单噪声 | 四级物理模型 |
| 域 ID | 无 | 顺序分配 |
| 确定性 | 依赖 NumPy 种子 | 完全可控 |
| 性能 | Python 循环 | Rust 迭代器 |

当前 Rust 实现提供了更精细的物理建模和更好的确定性保证。

---

## 7. 代码质量评估

### 7.1 优点

1. **文档完善**: 模块级、结构级、函数级文档完整
2. **测试充分**: 9 个单元测试覆盖主要路径
3. **零 unsafe**: 纯 Safe Rust 实现
4. **零分配** (PRNG): Xorshift64 无堆分配
5. **内联优化**: 热点函数标记 `#[inline]`

### 7.2 潜在问题

1. **魔法数字**: 散射振幅 0.05、Box-Muller 1e-10 等未命名常量
2. **硬编码范围**: 默认参数范围不可配置
3. **单文件长度**: 297 行，可接受但接近建议上限

### 7.3 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 备注 |
|------|-----------|-----------|------|
| `generate_domain` | O(1) | O(1) | 固定次数 RNG 调用 |
| `augment_frame` | O(n) | O(n) | n = frame.len() |
| `augment_batch` | O(b*k*n) | O(b*k*n) | b=batch, k=variants |
| `next_gaussian` | O(1) | O(1) | 2 次 RNG + 三角函数 |

---

## 8. 总结

`virtual_aug.rs` 是 MERIDIAN 架构中实现**虚拟域增强**的关键模块，通过参数化的四级物理变换模型 (房间尺度、反射调制、散射干扰、高斯噪声) 生成无限多样化的训练域。模块设计遵循以下原则：

1. **物理可解释性**: 每个变换对应真实物理现象
2. **确定性**: Xorshift64 PRNG 保证可复现性
3. **零依赖**: 仅依赖标准库，可移植性强
4. **类型安全**: 编译时保证内存安全和类型正确

该模块与 `domain.rs` (域分解)、`geometry.rs` (几何编码)、`rapid_adapt.rs` (快速适应) 共同构成完整的跨域泛化解决方案，是 WiFi-DensePose 应对真实环境部署挑战的核心技术之一。
