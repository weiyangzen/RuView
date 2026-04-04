# Research: training_bench.rs

## Executive Summary

`training_bench.rs` 是 WiFi-DensePose 训练流水线的基准测试套件，使用 Criterion 框架对核心训练组件进行性能测量。该文件专注于**确定性基准测试**——所有输入数据均通过固定公式生成，不使用任何随机数生成器或操作系统熵源，确保结果可复现。

---

## 1. 场景与职责

### 1.1 定位与用途

| 属性 | 描述 |
|------|------|
| **文件路径** | `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/benches/training_bench.rs` |
| **所属 Crate** | `wifi-densepose-train` v0.3.0 |
| **Benchmark 名称** | `training_bench` (定义于 `Cargo.toml` 第89-91行) |
| **Harness** | `false` (使用 Criterion 自定义运行器) |
| **运行命令** | `cargo bench -p wifi-densepose-train` |

### 1.2 核心职责

1. **性能回归检测**: 监控关键训练路径的性能变化
2. **子载波插值性能**: 测量 CSI 数据从 114→56 子载波的插值效率
3. **数据集访问延迟**: 评估 `SyntheticCsiDataset::get()` 的单样本和全 epoch 性能
4. **配置验证开销**: 确保 `TrainingConfig::validate()` 保持 O(1) 复杂度
5. **PCK 指标计算**: 测量纯 Rust 实现的姿态评估指标性能

### 1.3 设计哲学

```rust
// 文件头部注释明确声明的确定性原则
//! All benchmark inputs are constructed from fixed, deterministic data — no
//! `rand` crate or OS entropy is used. This ensures that benchmark numbers are
//! reproducible and that the benchmark harness itself cannot introduce
//! non-determinism.
```

---

## 2. 功能点目的

### 2.1 基准测试分组

| 分组 | 函数名 | 测试目标 | 业务意义 |
|------|--------|----------|----------|
| **子载波插值** | `bench_interp_114_to_56_batch32` | 批量插值 32 个窗口 (114→56) | 每 epoch 预处理性能 |
| | `bench_interp_scaling` | 不同源子载波数 (56/114/256/512→56) | 扩展性分析 |
| | `bench_compute_interp_weights` | 权重预计算 (114→56) | 数据集构建时的一次性开销 |
| **数据集** | `bench_synthetic_get` | 单样本 `dataset.get(42)` | 随机访问延迟 |
| | `bench_synthetic_epoch` | 全 epoch 迭代 (64/256/1024 样本) | 训练吞吐量 |
| **配置** | `bench_config_validate` | 配置验证 | 启动开销控制 |
| **指标** | `bench_pck_100_samples` | 100 样本 PCK 计算 | 验证阶段性能 |

### 2.2 关键设计决策

#### 2.2.1 确定性数据生成

```rust
// bench_interp_114_to_56_batch32 中的确定性数据构造
let arr = Array4::<f32>::from_shape_fn(
    (cfg.window_frames, cfg.num_antennas_tx * batch_size, cfg.num_antennas_rx, 114),
    |(t, tx, rx, k)| (t + tx + rx + k) as f32 * 0.001,  // 线性斜坡，无随机
);
```

#### 2.2.2 black_box 使用

所有被测函数均使用 `criterion::black_box` 包裹输入/输出，防止编译器优化消除被测代码：

```rust
b.iter(|| {
    let _ = interpolate_subcarriers(black_box(&arr), black_box(56));
});
```

#### 2.2.3 内联 PCK 实现

文件内嵌了一个独立的 PCK 计算实现（第152-168行），**刻意避免依赖 `metrics` 模块**：

```rust
/// Inline PCK@threshold computation for a single (pred, gt) sample.
#[inline(always)]
fn compute_pck(pred: &[[f32; 2]], gt: &[[f32; 2]], threshold: f32) -> f32
```

**设计原因**: `metrics` 模块需要 `tch-backend` feature（PyTorch 绑定），而基准测试需要在没有 GPU/ML 框架的环境下运行。

---

## 3. 具体技术实现

### 3.1 子载波插值基准

#### 3.1.1 批量插值测试 (114→56)

```rust
fn bench_interp_114_to_56_batch32(c: &mut Criterion) {
    let cfg = TrainingConfig::default();
    let batch_size = 32_usize;
    
    // 构造形状: [100, 3*32, 3, 114] = [T, tx_batch, rx, sc]
    let arr = Array4::<f32>::from_shape_fn(
        (cfg.window_frames, cfg.num_antennas_tx * batch_size, cfg.num_antennas_rx, 114),
        |(t, tx, rx, k)| (t + tx + rx + k) as f32 * 0.001,
    );
    
    c.bench_function("interp_114_to_56_batch32", |b| {
        b.iter(|| {
            let _ = interpolate_subcarriers(black_box(&arr), black_box(56));
        });
    });
}
```

**数据形状分析**:
- 时间帧: 100 (`window_frames`)
- 发射天线: 3 (`num_antennas_tx`) × 32 批次 = 96
- 接收天线: 3 (`num_antennas_rx`)
- 源子载波: 114 (`native_subcarriers`)
- 目标子载波: 56 (`num_subcarriers`)

**总元素数**: 100 × 96 × 3 × 114 = 3,283,200 f32 ≈ 12.5 MB

#### 3.1.2 缩放性测试

```rust
fn bench_interp_scaling(c: &mut Criterion) {
    let mut group = c.benchmark_group("interp_scaling");
    
    for src_sc in [56_usize, 114, 256, 512] {
        // ... 构造数组 ...
        group.bench_with_input(
            BenchmarkId::new("src_sc", src_sc),
            &src_sc,
            |b, &sc| {
                if sc == 56 {
                    // Identity case: 直接克隆，测量基线开销
                    b.iter(|| { let _ = arr.clone(); });
                } else {
                    b.iter(|| {
                        let _ = interpolate_subcarriers(black_box(&arr), black_box(56));
                    });
                }
            },
        );
    }
    group.finish();
}
```

**特殊处理**: 当 `src_sc == 56` 时，函数直接返回 `arr.clone()`，基准测试测量的是纯内存拷贝开销，作为比较基线。

### 3.2 数据集访问基准

#### 3.2.1 单样本访问

```rust
fn bench_synthetic_get(c: &mut Criterion) {
    let dataset = SyntheticCsiDataset::new(1000, SyntheticConfig::default());
    
    c.bench_function("synthetic_dataset_get", |b| {
        b.iter(|| {
            let _ = dataset.get(black_box(42)).expect("sample 42 must exist");
        });
    });
}
```

**被测代码路径**: `src/dataset.rs` 第902-942行

```rust
// SyntheticCsiDataset::get 核心逻辑
fn get(&self, idx: usize) -> Result<CsiSample, DatasetError> {
    // 1. 边界检查
    if idx >= self.num_samples { ... }
    
    // 2. 确定性振幅计算 (from_shape_fn 回调 self.amp_value)
    let amplitude = Array4::from_shape_fn((t, n_tx, n_rx, n_sc), |(frame, tx, rx, k)| {
        self.amp_value(idx, frame, tx, rx, k)  // 纯计算，无IO
    });
    
    // 3. 确定性相位计算
    let phase = Array4::from_shape_fn(..., |...| self.phase_value(...));
    
    // 4. 确定性关键点生成
    for j in 0..cfg.num_keypoints {
        let (x, y) = self.keypoint_xy(idx, j);
        keypoints[[j, 0]] = x.clamp(0.0, 1.0);
        keypoints[[j, 1]] = y.clamp(0.0, 1.0);
    }
    
    Ok(CsiSample { ... })
}
```

#### 3.2.2 全 Epoch 迭代

```rust
fn bench_synthetic_epoch(c: &mut Criterion) {
    let mut group = c.benchmark_group("synthetic_epoch");
    
    for n_samples in [64_usize, 256, 1024] {
        let dataset = SyntheticCsiDataset::new(n_samples, SyntheticConfig::default());
        
        group.bench_with_input(
            BenchmarkId::new("samples", n_samples),
            &n_samples,
            |b, &n| {
                b.iter(|| {
                    for i in 0..n {
                        let _ = dataset.get(black_box(i)).expect("sample must exist");
                    }
                });
            },
        );
    }
    group.finish();
}
```

### 3.3 PCK 计算基准

```rust
fn bench_pck_100_samples(c: &mut Criterion) {
    let num_samples = 100_usize;
    let num_joints = 17_usize;
    let threshold = 0.05_f32;
    
    // 使用正弦函数生成确定性预测/GT对
    let samples: Vec<(Vec<[f32; 2]>, Vec<[f32; 2]>)> = (0..num_samples)
        .map(|i| {
            let pred: Vec<[f32; 2]> = (0..num_joints)
                .map(|j| {
                    [
                        ((i as f32 * 0.03 + j as f32 * 0.05).sin() * 0.5 + 0.5).clamp(0.0, 1.0),
                        (j as f32 * 0.04 + 0.2_f32).clamp(0.0, 1.0),
                    ]
                })
                .collect();
            let gt: Vec<[f32; 2]> = ... // GT 与 pred 有微小偏移 (+0.01)
            (pred, gt)
        })
        .collect();
    
    c.bench_function("pck_100_samples", |b| {
        b.iter(|| {
            let total: f32 = samples
                .iter()
                .map(|(p, g)| compute_pck(black_box(p), black_box(g), threshold))
                .sum();
            let _ = total / num_samples as f32;
        });
    });
}
```

**内联 PCK 算法**:

```rust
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
            (dx * dx + dy * dy).sqrt() <= threshold  // 欧氏距离阈值判断
        })
        .count();
    
    correct as f32 / n as f32
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖模块调用图

```
training_bench.rs
├── wifi_densepose_train::config::TrainingConfig
│   └── src/config.rs (第34-155行)
│       └── validate() -> O(1) 字段检查
│
├── wifi_densepose_train::dataset::{CsiDataset, SyntheticCsiDataset, SyntheticConfig}
│   └── src/dataset.rs
│       ├── SyntheticCsiDataset::new() 第866-868行
│       ├── CsiDataset::get() trait 方法 第113行
│       └── SyntheticCsiDataset::get() 实现 第902-942行
│           ├── amp_value() 第872-876行: 0.5 + 0.3 * sin(2π * (idx*0.01 + t*0.1 + k*0.05))
│           ├── phase_value() 第880-885行: 2π * k/n_sc * (tx+1) * (rx+1)
│           └── keypoint_xy() 第889-894行: 确定性关键点生成
│
└── wifi_densepose_train::subcarrier::{compute_interp_weights, interpolate_subcarriers}
    └── src/subcarrier.rs
        ├── interpolate_subcarriers() 第42-77行
        │   └── 线性插值: src[i0] * (1-w) + src[i1] * w
        └── compute_interp_weights() 第97-121行
            └── 端点对齐映射: pos = k * (src_sc-1) / (target_sc-1)
```

### 4.2 Criterion 注册

```rust
// 第215-229行
criterion_group!(
    benches,
    // Subcarrier interpolation
    bench_interp_114_to_56_batch32,
    bench_interp_scaling,
    bench_compute_interp_weights,
    // Dataset
    bench_synthetic_get,
    bench_synthetic_epoch,
    // Config
    bench_config_validate,
    // Metrics (pure Rust, no tch)
    bench_pck_100_samples,
);
criterion_main!(benches);
```

### 4.3 外部依赖

| Crate | 用途 | 版本 |
|-------|------|------|
| `criterion` | 基准测试框架 | workspace |
| `ndarray` | 多维数组操作 | workspace |
| `wifi-densepose-train` | 被测 crate | 0.3.0 (local) |

---

## 5. 依赖与外部交互

### 5.1 Feature 依赖分析

`training_bench.rs` **不依赖** `tch-backend` feature，这是有意设计：

```toml
# Cargo.toml 相关配置
[features]
default = []
tch-backend = ["tch"]  # 仅训练二进制需要

dev-dependencies
criterion.workspace = true  # 基准测试仅需 criterion
```

**模块可用性**:

| 模块 | 是否可用 | 原因 |
|------|----------|------|
| `config` | ✅ | 无 feature gate |
| `dataset` | ✅ | 无 feature gate |
| `subcarrier` | ✅ | 无 feature gate |
| `metrics` | ❌ | `#[cfg(feature = "tch-backend")]` |
| `trainer` | ❌ | `#[cfg(feature = "tch-backend")]` |
| `model` | ❌ | `#[cfg(feature = "tch-backend")]` |

这就是为什么 PCK 计算需要内联实现，而非复用 `metrics::compute_pck`。

### 5.2 与训练流水线的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                     Training Pipeline                           │
├─────────────────────────────────────────────────────────────────┤
│  training_bench.rs (性能监控)                                    │
│  ├── 测量: interpolate_subcarriers() ◄── 每次 epoch 预处理调用   │
│  ├── 测量: SyntheticCsiDataset::get() ◄── DataLoader 迭代        │
│  ├── 测量: TrainingConfig::validate() ◄── 启动时验证             │
│  └── 测量: PCK 计算 ◄── 验证阶段指标                             │
├─────────────────────────────────────────────────────────────────┤
│  src/bin/train.rs (主入口)                                       │
│  └── 调用: Trainer::train() (需 tch-backend)                     │
├─────────────────────────────────────────────────────────────────┤
│  src/trainer.rs (训练循环)                                       │
│  ├── 使用: make_batches() -> 调用 dataset.get()                  │
│  ├── 使用: interpolate_subcarriers() (通过 MmFiDataset)          │
│  └── 使用: MetricsAccumulator (PCK 计算，需 tch-backend)         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 代码重复风险

**问题**: `compute_pck` 函数与 `src/metrics.rs` 中的实现重复。

```rust
// training_bench.rs 第152-168行 (内联实现)
fn compute_pck(pred: &[[f32; 2]], gt: &[[f32; 2]], threshold: f32) -> f32

// src/metrics.rs 第338-370行 (正式实现)
pub fn compute_pck(
    pred_kpts: &Array2<f32>,
    gt_kpts: &Array2<f32>,
    visibility: &Array1<f32>,
    threshold: f32,
) -> (usize, usize, f32)
```

**风险**: 算法变更时需要同步修改两处，容易遗漏。

**缓解**: 当前实现简单且稳定（欧氏距离比较），变更概率低。

#### 6.1.2 内存使用

```rust
// bench_interp_114_to_56_batch32 分配约 12.5 MB 输入数据
// 输出数组同样大小，峰值约 25 MB
// 这在现代系统上可接受，但在内存受限环境可能成问题
```

#### 6.1.3 未覆盖的代码路径

| 组件 | 基准测试覆盖 | 未覆盖路径 |
|------|-------------|-----------|
| `interpolate_subcarriers` | ✅ 线性插值 | ❌ `interpolate_subcarriers_sparse` (使用 ruvector-solver) |
| `SyntheticCsiDataset` | ✅ get() | ❌ 与 `MmFiDataset` 的对比 |
| `DataLoader` | ❌ | 批量构造、shuffle、迭代 |
| `TrainingConfig` | ✅ validate() | ❌ from_json(), to_json() |

### 6.2 边界条件

#### 6.2.1 插值边界

```rust
// interpolate_subcarriers 的边界处理 (src/subcarrier.rs 第48-50行)
if n_sc == target_sc {
    return arr.clone();  // Identity 情况
}
```

基准测试 `bench_interp_scaling` 包含 identity case 作为基线。

#### 6.2.2 数据集边界

```rust
// SyntheticCsiDataset::get 边界检查 (src/dataset.rs 第903-908行)
if idx >= self.num_samples {
    return Err(DatasetError::IndexOutOfBounds { idx, len: self.num_samples });
}
```

基准测试使用硬编码索引 `42`，假设 `n_samples >= 1000`。

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加稀疏插值基准**

```rust
// 建议添加
fn bench_interp_sparse_114_to_56(c: &mut Criterion) {
    use wifi_densepose_train::subcarrier::interpolate_subcarriers_sparse;
    // ...
}
```

2. **添加 DataLoader 基准**

```rust
// 建议添加
fn bench_dataloader_iteration(c: &mut Criterion) {
    use wifi_densepose_train::dataset::DataLoader;
    // 测试批量构造和 shuffle 性能
}
```

3. **添加内存分配追踪**

```rust
// 使用 criterion::BenchmarkGroup::throughput 报告吞吐量
group.throughput(Throughput::Elements(batch_size as u64));
```

#### 6.3.2 中期改进

1. **条件编译统一 PCK 实现**

```rust
// 在 metrics.rs 中添加 no-tch 版本
#[cfg(not(feature = "tch-backend"))]
pub fn compute_pck_simple(pred: &[[f32; 2]], gt: &[[f32; 2]], threshold: f32) -> f32 {
    // 简单实现供基准测试使用
}
```

2. **添加多线程基准**

```rust
// 测试 dataset 的 Send + Sync 边界
fn bench_concurrent_dataset_access(c: &mut Criterion) {
    use std::thread;
    // 多线程同时调用 dataset.get()
}
```

#### 6.3.3 长期改进

1. **与 CI 集成**: 配置 `critcmp` 进行跨版本性能比较
2. **火焰图生成**: 集成 `pprof` 进行性能分析
3. **内存基准**: 使用 `dhat` 或 `heaptrack` 监控分配模式

### 6.4 性能基线参考

基于代码分析的预期性能特征（实际数值需运行 `cargo bench` 获取）：

| 基准 | 预期量级 | 瓶颈 |
|------|----------|------|
| `interp_114_to_56_batch32` | ~10-50 ms | 内存带宽 (线性扫描) |
| `synthetic_dataset_get` | ~100-500 µs | CPU 计算 (sin/cos) |
| `synthetic_epoch/1024` | ~100-500 ms | 累积计算开销 |
| `config_validate` | ~1-10 µs | 分支预测 |
| `pck_100_samples` | ~10-50 µs | 内存访问模式 |

---

## 7. 相关文件索引

| 文件 | 角色 | 关键行号 |
|------|------|----------|
| `benches/training_bench.rs` | 本文件 | 1-229 |
| `Cargo.toml` | 基准测试配置 | 89-91 |
| `src/lib.rs` | 模块导出 | 46-79 |
| `src/config.rs` | TrainingConfig | 34-398 |
| `src/dataset.rs` | SyntheticCsiDataset | 799-947 |
| `src/subcarrier.rs` | interpolate_subcarriers | 42-77 |
| `src/metrics.rs` | PCK/OKS 实现 | 338-462 |
| `tests/test_subcarrier.rs` | 插值单元测试 | 1-389 |
| `tests/test_dataset.rs` | 数据集单元测试 | 1-460 |
| `tests/test_metrics.rs` | 指标单元测试 | 1-413 |
| `tests/test_config.rs` | 配置单元测试 | 1-457 |
| `src/bin/train.rs` | 训练入口 | 85-277 |
| `src/trainer.rs` | 训练循环 | 111-347 |

---

*文档生成时间: 2026-04-05*  
*研究执行器: kimi (k2p5)*
