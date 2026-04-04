# WiFi-DensePose Training Benchmarks 深度研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/benches/`  
> **目标文件**: `training_bench.rs`  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`benches/` 目录位于 `wifi-densepose-train` crate 中，是该训练管道的**性能基准测试套件**。该目录仅包含一个文件 `training_bench.rs`，使用 Rust 生态中标准的 [Criterion.rs](https://bheisler.github.io/criterion.rs/book/) 基准测试框架。

### 1.2 核心职责

该基准测试文件承担以下关键职责：

| 职责 | 说明 |
|------|------|
| **性能回归检测** | 监控关键训练组件的性能变化，防止代码变更引入性能退化 |
| **算法效率评估** | 量化子载波插值、数据集加载、配置验证等操作的执行效率 |
| **容量规划依据** | 为训练基础设施的硬件选型和参数调优提供数据支撑 |
| **确定性验证** | 所有测试数据均为确定性生成（无随机数/OS熵），确保结果可复现 |

### 1.3 运行方式

```bash
# 运行所有基准测试
cargo bench -p wifi-densepose-train

# Criterion HTML 报告输出位置
target/criterion/
```

---

## 2. 功能点目的

### 2.1 基准测试分组概览

`training_bench.rs` 定义了 **7 个基准测试函数**，分为 4 个功能组：

```
┌─────────────────────────────────────────────────────────────────┐
│                     Benchmark Groups                            │
├─────────────────────────────────────────────────────────────────┤
│ 1. Subcarrier Interpolation (3 benches)                         │
│    - interp_114_to_56_batch32                                   │
│    - interp_scaling (parametrized: 56, 114, 256, 512)           │
│    - compute_interp_weights_114_56                              │
├─────────────────────────────────────────────────────────────────┤
│ 2. Synthetic Dataset (2 benches)                                │
│    - synthetic_dataset_get                                      │
│    - synthetic_epoch (parametrized: 64, 256, 1024 samples)      │
├─────────────────────────────────────────────────────────────────┤
│ 3. Configuration (1 bench)                                      │
│    - config_validate                                            │
├─────────────────────────────────────────────────────────────────┤
│ 4. Metrics - PCK Computation (1 bench)                          │
│    - pck_100_samples                                            │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点详细目的

#### 2.2.1 子载波插值基准 (Subcarrier Interpolation)

**业务背景**: WiFi-DensePose 模型期望输入 56 个子载波，但原始 MM-Fi 数据集提供 114 个子载波。需要在预处理阶段进行插值降采样。

| 基准函数 | 目的 |
|---------|------|
| `bench_interp_114_to_56_batch32` | 测量训练时每个 batch 的插值开销，shape: `[100, 9, 3, 114] → [100, 9, 3, 56]` |
| `bench_interp_scaling` | 评估不同源子载波数量下的插值性能，验证算法复杂度 |
| `bench_compute_interp_weights` | 测量权重预计算开销（数据集构建时执行一次）|

#### 2.2.2 合成数据集基准 (Synthetic Dataset)

**业务背景**: `SyntheticCsiDataset` 提供完全确定性的合成数据，用于单元测试、集成测试和 dry-run 验证。

| 基准函数 | 目的 |
|---------|------|
| `bench_synthetic_get` | 测量单样本随机访问延迟 |
| `bench_synthetic_epoch` | 测量完整 epoch 迭代性能，评估数据集规模扩展性 |

#### 2.2.3 配置验证基准 (Config Validation)

| 基准函数 | 目的 |
|---------|------|
| `bench_config_validate` | 确保 `TrainingConfig::validate()` 保持 O(1) 复杂度，不随配置规模增长 |

#### 2.2.4 PCK 计算基准 (Percentage of Correct Keypoints)

**业务背景**: PCK 是姿态估计的核心评估指标，计算预测关键点与真实值的匹配率。

| 基准函数 | 目的 |
|---------|------|
| `bench_pck_100_samples` | 测量纯 Rust 实现的 PCK 计算性能（无 tch 依赖），用于评估指标计算瓶颈 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 子载波插值流程

```rust
// 核心算法: 线性插值 (src/subcarrier.rs:42-77)
pub fn interpolate_subcarriers(arr: &Array4<f32>, target_sc: usize) -> Array4<f32> {
    // 1. 边界检查
    assert!(target_sc > 0, "target_sc must be > 0");
    
    // 2. 快速路径: 无需插值
    if n_sc == target_sc { return arr.clone(); }
    
    // 3. 预计算插值权重 (每个目标位置对应的源索引和分数)
    let weights = compute_interp_weights(n_sc, target_sc);
    // weights: Vec<(usize, usize, f32)> = (i0, i1, frac)
    // 输出[k] = src[i0] * (1 - frac) + src[i1] * frac
    
    // 4. 四维嵌套循环应用插值
    for t in 0..n_t {
        for tx in 0..n_tx {
            for rx in 0..n_rx {
                // 对每个时间帧、TX天线、RX天线分别插值
                for (k, &(i0, i1, w)) in weights.iter().enumerate() {
                    out[[t, tx, rx, k]] = src_slice[i0] * (1.0 - w) + src_slice[i1] * w;
                }
            }
        }
    }
}
```

**权重计算算法** (src/subcarrier.rs:97-121):

```rust
pub fn compute_interp_weights(src_sc: usize, target_sc: usize) -> Vec<(usize, usize, f32)> {
    for k in 0..target_sc {
        // 端点对齐映射: 0→0, (target_sc-1)→(src_sc-1)
        let pos = k as f32 * (src_sc - 1) as f32 / (target_sc - 1) as f32;
        let i0 = pos.floor() as usize;
        let i1 = pos.ceil() as usize;
        let frac = pos - pos.floor();
        weights.push((i0, i1, frac));
    }
}
```

#### 3.1.2 合成数据集生成流程

```rust
// SyntheticCsiDataset 确定性生成模型 (src/dataset.rs:871-894)

// 幅度模型: A = 0.5 + 0.3 * sin(2π * (idx * 0.01 + t * 0.1 + k * 0.05))
fn amp_value(&self, idx: usize, t: usize, _tx: usize, _rx: usize, k: usize) -> f32 {
    let phase = 2.0 * std::f32::consts::PI
        * (idx as f32 * 0.01 + t as f32 * 0.1 + k as f32 * 0.05);
    0.5 + 0.3 * phase.sin()
}

// 相位模型: φ = (2π * k / n_sc) * (tx + 1) * (rx + 1)
fn phase_value(&self, _idx: usize, _t: usize, tx: usize, rx: usize, k: usize) -> f32 {
    (2.0 * std::f32::consts::PI * k as f32 / n_sc)
        * (tx as f32 + 1.0)
        * (rx as f32 + 1.0)
}

// 关键点模型
fn keypoint_xy(&self, idx: usize, j: usize) -> (f32, f32) {
    let x = 0.5 + 0.1 * sin(2π * idx * 0.007 + j);
    let y = 0.3 + j * 0.04;
    (x.clamp(0.0, 1.0), y.clamp(0.0, 1.0))
}
```

#### 3.1.3 PCK 计算流程

```rust
// 内联 PCK 计算 (benches/training_bench.rs:152-168)
#[inline(always)]
fn compute_pck(pred: &[[f32; 2]], gt: &[[f32; 2]], threshold: f32) -> f32 {
    let n = pred.len();
    if n == 0 { return 0.0; }
    
    let correct = pred
        .iter()
        .zip(gt.iter())
        .filter(|(p, g)| {
            let dx = p[0] - g[0];
            let dy = p[1] - g[1];
            (dx * dx + dy * dy).sqrt() <= threshold  // 欧氏距离
        })
        .count();
    
    correct as f32 / n as f32
}
```

### 3.2 关键数据结构

#### 3.2.1 训练配置 (TrainingConfig)

```rust
// src/config.rs:34-155
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TrainingConfig {
    // 数据/信号参数
    pub num_subcarriers: usize,      // 默认: 56
    pub native_subcarriers: usize,   // 默认: 114 (MM-Fi)
    pub num_antennas_tx: usize,      // 默认: 3
    pub num_antennas_rx: usize,      // 默认: 3
    pub window_frames: usize,        // 默认: 100
    pub heatmap_size: usize,         // 默认: 56
    
    // 模型参数
    pub num_keypoints: usize,        // 默认: 17 (COCO)
    pub num_body_parts: usize,       // 默认: 24
    pub backbone_channels: usize,    // 默认: 256
    
    // 优化参数
    pub batch_size: usize,           // 默认: 8
    pub learning_rate: f64,          // 默认: 1e-3
    pub weight_decay: f64,           // 默认: 1e-4
    pub num_epochs: usize,           // 默认: 50
    pub warmup_epochs: usize,        // 默认: 5
    pub lr_milestones: Vec<usize>,   // 默认: [30, 45]
    pub lr_gamma: f64,               // 默认: 0.1
    pub grad_clip_norm: f64,         // 默认: 1.0
    
    // 损失权重
    pub lambda_kp: f64,              // 默认: 0.3
    pub lambda_dp: f64,              // 默认: 0.6
    pub lambda_tr: f64,              // 默认: 0.1
    
    // 验证/检查点
    pub val_every_epochs: usize,     // 默认: 1
    pub early_stopping_patience: usize, // 默认: 10
    pub checkpoint_dir: PathBuf,
    pub log_dir: PathBuf,
    pub save_top_k: usize,           // 默认: 3
    
    // 设备
    pub use_gpu: bool,               // 默认: false
    pub gpu_device_id: i64,          // 默认: 0
    pub num_workers: usize,          // 默认: 4
    
    // 可复现性
    pub seed: u64,                   // 默认: 42
}
```

#### 3.2.2 CSI 样本结构

```rust
// src/dataset.rs:60-93
pub struct CsiSample {
    /// Shape: [window_frames, n_tx, n_rx, n_subcarriers]
    pub amplitude: Array4<f32>,
    /// Shape: [window_frames, n_tx, n_rx, n_subcarriers]
    pub phase: Array4<f32>,
    /// COCO 17-keypoint, Shape: [17, 2] (x, y)
    pub keypoints: Array2<f32>,
    /// Shape: [17], 值: 0=未标注, 1=标注但不可见, 2=可见
    pub keypoint_visibility: Array1<f32>,
    pub subject_id: u32,
    pub action_id: u32,
    pub frame_id: u64,
}
```

#### 3.2.3 合成数据集配置

```rust
// src/dataset.rs:803-829
pub struct SyntheticConfig {
    pub num_subcarriers: usize,      // 默认: 56
    pub num_antennas_tx: usize,      // 默认: 3
    pub num_antennas_rx: usize,      // 默认: 3
    pub window_frames: usize,        // 默认: 100
    pub num_keypoints: usize,        // 默认: 17
    pub signal_frequency_hz: f32,    // 默认: 2.4e9 Hz
}
```

### 3.3 协议与接口

#### 3.3.1 Criterion 基准测试协议

```rust
// 基准测试注册 (benches/training_bench.rs:215-229)
criterion_group!(
    benches,
    // 子载波插值
    bench_interp_114_to_56_batch32,
    bench_interp_scaling,
    bench_compute_interp_weights,
    // 数据集
    bench_synthetic_get,
    bench_synthetic_epoch,
    // 配置
    bench_config_validate,
    // 指标
    bench_pck_100_samples,
);
criterion_main!(benches);
```

#### 3.3.2 数据集 Trait 接口

```rust
// src/dataset.rs:99-122
pub trait CsiDataset: Send + Sync {
    fn len(&self) -> usize;
    fn get(&self, idx: usize) -> Result<CsiSample, DatasetError>;
    fn is_empty(&self) -> bool { self.len() == 0 }
    fn name(&self) -> &str;
}
```

### 3.4 关键命令

| 命令 | 用途 |
|------|------|
| `cargo bench -p wifi-densepose-train` | 运行所有基准测试 |
| `cargo bench -p wifi-densepose-train -- interp` | 仅运行插值相关基准 |
| `cargo bench -p wifi-densepose-train -- --save-baseline main` | 保存基线结果 |
| `cargo bench -p wifi-densepose-train -- --baseline main` | 与基线对比 |

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖图

```
benches/training_bench.rs
    │
    ├──► src/lib.rs (公共导出)
    │       ├──► config::TrainingConfig
    │       ├──► dataset::{CsiDataset, SyntheticCsiDataset, SyntheticConfig}
    │       └──► subcarrier::{compute_interp_weights, interpolate_subcarriers}
    │
    ├──► src/config.rs (TrainingConfig 实现)
    │       ├──► validate() 方法
    │       └──► Default trait
    │
    ├──► src/dataset.rs (数据集实现)
    │       ├──► SyntheticCsiDataset::new()
    │       ├──► SyntheticCsiDataset::get()
    │       └──► SyntheticConfig::default()
    │
    ├──► src/subcarrier.rs (插值实现)
    │       ├──► interpolate_subcarriers()
    │       └──► compute_interp_weights()
    │
    └──► 外部依赖
            ├──► criterion (基准框架)
            └──► ndarray (数组操作)
```

### 4.2 关键代码路径

| 路径 | 行号 | 说明 |
|------|------|------|
| `benches/training_bench.rs` | 28-51 | `bench_interp_114_to_56_batch32` |
| `benches/training_bench.rs` | 54-83 | `bench_interp_scaling` (参数化基准) |
| `benches/training_bench.rs` | 86-93 | `bench_compute_interp_weights` |
| `benches/training_bench.rs` | 99-108 | `bench_synthetic_get` |
| `benches/training_bench.rs` | 111-131 | `bench_synthetic_epoch` |
| `benches/training_bench.rs` | 137-145 | `bench_config_validate` |
| `benches/training_bench.rs` | 171-209 | `bench_pck_100_samples` |
| `src/subcarrier.rs` | 42-77 | `interpolate_subcarriers` 实现 |
| `src/subcarrier.rs` | 97-121 | `compute_interp_weights` 实现 |
| `src/dataset.rs` | 859-947 | `SyntheticCsiDataset` 实现 |
| `src/config.rs` | 264-397 | `TrainingConfig::validate` 实现 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```toml
# Cargo.toml [dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }
```

### 5.2 间接依赖 (通过 crate 内部)

| 依赖 | 用途 |
|------|------|
| `ndarray` | 多维数组操作，CSI 数据存储 |
| `wifi-densepose-train` (自身) | 被测代码 |

### 5.3 被测模块导出关系

```rust
// src/lib.rs 公共导出 (行 72-88)
pub use config::TrainingConfig;
pub use dataset::{CsiDataset, CsiSample, DataLoader, MmFiDataset, SyntheticCsiDataset, SyntheticConfig};
pub use error::{ConfigError, DatasetError, SubcarrierError, TrainError};
pub use error::TrainResult as TrainResultAlias;
pub use subcarrier::{compute_interp_weights, interpolate_subcarriers, select_subcarriers_by_variance};
```

### 5.4 外部调用方

| 调用方 | 用途 |
|--------|------|
| CI/CD 流水线 | 性能回归检测 |
| 开发者本地测试 | 优化前后的性能对比 |
| Criterion HTML 报告 | 可视化性能趋势 |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 描述 | 影响 |
|---------|------|------|
| **中** | 基准测试数据为确定性合成数据，可能与真实 MM-Fi 数据分布不同 | 性能估计可能存在偏差 |
| **低** | `interpolate_subcarriers` 使用四重嵌套循环，未利用 SIMD | 大规模数据时性能受限 |
| **低** | PCK 基准使用纯 Rust 实现，与生产环境 tch 实现可能不一致 | 基准结果可能不反映真实指标计算成本 |
| **低** | 缺少内存分配基准（如 `interpolate_subcarriers` 的内存分配模式） | 无法检测内存压力问题 |

### 6.2 边界条件

| 边界 | 当前处理 | 说明 |
|------|---------|------|
| `target_sc == 0` | Panic (断言失败) | 插值目标不能为零 |
| `src_sc == target_sc` | 快速路径: 直接 clone | 避免不必要的计算 |
| 空数据集 | 基准测试使用固定大小 (64-1024) | 未测试空数据集性能 |
| 超大子载波数 | 测试最大 512 | 更大值 (如 2048) 未覆盖 |

### 6.3 改进建议

#### 6.3.1 短期改进 (Low-hanging fruit)

1. **添加内存基准**: 使用 `criterion::Benchmark::sample_size` 和自定义测量器跟踪内存分配
   ```rust
   // 建议添加
   fn bench_interp_memory(c: &mut Criterion) {
       c.bench_function("interp_memory_alloc", |b| {
           b.iter_with_large_drop(|| {
               interpolate_subcarriers(black_box(&arr), black_box(56))
           });
       });
   }
   ```

2. **扩展参数范围**: 添加 1024、2048 子载波测试，覆盖更广泛的硬件配置

3. **添加并发基准**: 测试多线程数据加载性能
   ```rust
   fn bench_dataloader_parallel(c: &mut Criterion) {
       // 测试不同 num_workers 下的吞吐
   }
   ```

#### 6.3.2 中期改进

1. **SIMD 优化插值**: 使用 `packed_simd` 或 `std::simd` 加速内层循环
   ```rust
   // 当前实现
   for (k, &(i0, i1, w)) in weights.iter().enumerate() {
       out[[t, tx, rx, k]] = src_slice[i0] * (1.0 - w) + src_slice[i1] * w;
   }
   // 可优化为 SIMD 批量处理
   ```

2. **真实数据基准**: 添加基于小型真实 MM-Fi 数据子集的基准测试

3. **端到端训练步骤基准**: 添加单个训练步骤的基准（前向+反向传播）

#### 6.3.3 长期改进

1. **GPU 性能基准**: 当 `tch-backend` 启用时，添加 CUDA 内核性能测试

2. **分布式训练基准**: 多节点数据并行场景下的扩展性测试

3. **持续性能监控**: 集成到 CI 中，自动检测性能回归并生成趋势图

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 文档完善，意图清晰 |
| 可维护性 | ★★★★☆ | 结构清晰，但缺少错误处理测试 |
| 性能意识 | ★★★★☆ | 使用 `black_box` 防止优化，但缺少内存基准 |
| 确定性 | ★★★★★ | 完全确定性，无随机数依赖 |
| 覆盖度 | ★★★☆☆ | 核心路径覆盖，但边界条件测试不足 |

---

## 7. 附录

### 7.1 相关文件清单

| 文件路径 | 类型 | 说明 |
|---------|------|------|
| `benches/training_bench.rs` | 基准代码 | 本研究目标文件 |
| `src/lib.rs` | 库入口 | 公共 API 导出 |
| `src/config.rs` | 配置模块 | TrainingConfig 实现 |
| `src/dataset.rs` | 数据集模块 | SyntheticCsiDataset 实现 |
| `src/subcarrier.rs` | 信号处理 | 插值算法实现 |
| `Cargo.toml` | 配置 | 依赖定义 |
| `tests/test_dataset.rs` | 测试 | 数据集集成测试 |
| `tests/test_config.rs` | 测试 | 配置验证测试 |

### 7.2 基准测试执行示例输出

```
     Running benches/training_bench.rs (target/release/deps/training_bench-xxx)

interp_114_to_56_batch32
    time:   [123.45 µs 125.67 µs 128.12 µs]
    change: [-2.3% -1.2% +0.1%] (p = 0.08 > 0.05)
    
synthetic_dataset_get
    time:   [456.78 ns 459.12 ns 462.34 ns]
    
config_validate
    time:   [12.34 ns 12.56 ns 12.78 ns]
```

---

*文档结束*
