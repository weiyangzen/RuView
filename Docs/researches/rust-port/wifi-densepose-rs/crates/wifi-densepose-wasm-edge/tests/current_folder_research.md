# WiFi-DensePose WASM Edge Tests 深度研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/tests`  
**研究范围**: 集成测试、性能基准测试、预算合规测试  
**执行器**: kimi (k2p5)  
**文档版本**: 1.0  
**日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`tests/` 目录位于 `wifi-densepose-wasm-edge` crate 中，是该 WASM 边缘计算库的综合测试套件，负责验证 **ADR-041 架构** 下 24 个供应商集成模块的正确性、性能和预算合规性。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **功能验证** | 验证 24 个 WASM 边缘模块的初始化、基本操作和边界条件处理 |
| **性能基准** | 测量每个模块的帧处理延迟（mean/p50/p95/p99）和吞吐量 |
| **预算合规** | 确保模块满足 ADR-041 定义的预算层级（L<2ms, S<5ms, H<10ms）|
| **交叉集成** | 验证模块间的数据流和协同工作能力 |

### 1.3 测试架构层级

```
测试层级结构:
├── 单元测试 (内联于 src/ 各模块中)
├── 集成测试 (tests/ 目录 - 本研究对象)
│   ├── vendor_modules_test.rs    (72+ 功能测试)
│   ├── vendor_modules_bench.rs   (24 模块性能基准)
│   └── budget_compliance.rs      (24 模块预算合规)
└── 交叉模块测试 (集成测试内)
```

---

## 2. 功能点目的

### 2.1 被测试的 24 个 WASM 模块

测试覆盖 ADR-041 Category 7 的全部 24 个供应商集成模块，按功能域组织：

#### Signal Intelligence (6 模块)
| 模块 | Event ID 范围 | 预算层级 | 核心功能 |
|------|--------------|----------|----------|
| `sig_coherence_gate` | 710-712 | L | 基于 Z-score 的相干门控帧过滤 |
| `sig_flash_attention` | 700-702 | S | 子载波数据上的 Flash Attention 空间聚焦估计 |
| `sig_sparse_recovery` | 715-717 | H | CSI 稀疏信号恢复与丢失检测 |
| `sig_temporal_compress` | 705-707 | S | 时序数据压缩与层级转换 |
| `sig_optimal_transport` | 725-727 | S | 最优传输距离计算与分布偏移检测 |
| `sig_mincut_person_match` | 720-722 | H | 基于最小割的多人跟踪匹配 |

#### Adaptive Learning (4 模块)
| 模块 | Event ID 范围 | 预算层级 | 核心功能 |
|------|--------------|----------|----------|
| `lrn_dtw_gesture_learn` | 730-733 | H | DTW 动态时间规整手势学习 |
| `lrn_anomaly_attractor` | 735-738 | S | 吸引子动力学异常检测 |
| `lrn_meta_adapt` | 740-743 | S | 元学习自适应参数优化 |
| `lrn_ewc_lifelong` | 745-748 | L | EWC 弹性权重巩固终身学习 |

#### Spatial Reasoning (3 模块)
| 模块 | Event ID 范围 | 预算层级 | 核心功能 |
|------|--------------|----------|----------|
| `spt_micro_hnsw` | 765-768 | S | Micro-HNSW 向量近似最近邻搜索 |
| `spt_pagerank_influence` | 760-762 | S | PageRank 影响力分析 |
| `spt_spiking_tracker` | 770-773 | S | 脉冲神经网络区域跟踪 |

#### Temporal Analysis (3 模块)
| 模块 | Event ID 范围 | 预算层级 | 核心功能 |
|------|--------------|----------|----------|
| `tmp_pattern_sequence` | 790-793 | L | 时序模式序列分析 |
| `tmp_temporal_logic_guard` | 795-797 | L | 线性时序逻辑守卫验证 |
| `tmp_goap_autonomy` | 800-803 | S | GOAP 目标导向行动规划 |

#### AI Security (2 模块)
| 模块 | Event ID 范围 | 预算层级 | 核心功能 |
|------|--------------|----------|----------|
| `ais_prompt_shield` | 820-823 | S | 重放攻击/注入检测防护 |
| `ais_behavioral_profiler` | 825-828 | S | 行为画像与异常检测 |

#### Quantum-Inspired (2 模块)
| 模块 | Event ID 范围 | 预算层级 | 核心功能 |
|------|--------------|----------|----------|
| `qnt_quantum_coherence` | 850-852 | H | 量子相干监测 |
| `qnt_interference_search` | 855-857 | H | Grover 启发的干涉搜索 |

#### Autonomous Systems (2 模块)
| 模块 | Event ID 范围 | 预算层级 | 核心功能 |
|------|--------------|----------|----------|
| `aut_psycho_symbolic` | 880-883 | H | 心理符号推理引擎 |
| `aut_self_healing_mesh` | 885-888 | S | 自愈合网格网络管理 |

#### Exotic / Research (2 模块)
| 模块 | Event ID 范围 | 预算层级 | 核心功能 |
|------|--------------|----------|----------|
| `exo_time_crystal` | 680-682 | H | 时间晶体周期性检测 |
| `exo_hyperbolic_space` | 685-687 | S | 双曲空间嵌入与层级定位 |

---

## 3. 具体技术实现

### 3.1 测试文件架构

#### 3.1.1 `vendor_modules_test.rs` (1180 行)

**测试结构**: 每个模块 3 个测试 × 24 模块 + 3 交叉测试 = **75 个测试**

```rust
// 测试命名规范: {模块名}_{测试类型}
// 示例:
#[test]
fn sig_coherence_gate_init() { ... }           // 初始化测试
#[test]
fn sig_coherence_gate_accepts_coherent_signal() { ... }  // 功能测试
#[test]
fn sig_coherence_gate_coherence_drops_with_noisy_deltas() { ... }  // 边界测试
```

**测试数据生成器**:
```rust
fn coherent_phases(n: usize, value: f32) -> Vec<f32>      // 相干相位
fn incoherent_phases(n: usize) -> Vec<f32>                // 非相干相位
fn sine_amplitudes(n: usize, amplitude: f32, period: usize) -> Vec<f32>  // 正弦幅度
fn uniform_amplitudes(n: usize, value: f32) -> Vec<f32>   // 均匀幅度
fn ramp_amplitudes(n: usize, start: f32, end: f32) -> Vec<f32>  // 斜坡幅度
fn person_variance_pattern(n: usize, pattern_id: usize) -> Vec<f32>  // 多人方差模式
fn normal_frame_input() -> FrameInput                     // 正常帧输入
```

#### 3.1.2 `vendor_modules_bench.rs` (363 行)

**基准测试配置**:
```rust
const BENCH_ITERS: usize = 1000;  // 每模块 1000 次迭代

struct BenchResult {
    name: &'static str,
    tier: &'static str,           // L/S/H 预算层级
    total_ns: u128,
    iters: usize,
    mean_us: f64,
    p50_us: f64,
    p95_us: f64,
    p99_us: f64,
    fps_at_20hz_headroom: f64,    // 20Hz 帧率下的余量倍数
}
```

**性能指标计算**:
```rust
// 预热阶段: 50 次迭代
for i in 0..50 { body(i); }

// 正式测试: 1000 次迭代，记录每次耗时
let t0 = Instant::now();
body(50 + i);
durations_ns.push(t0.elapsed().as_nanos());

// 统计计算
let mean_us = durations_ns.iter().sum::<u128>() as f64 / durations_ns.len() as f64 / 1000.0;
let p99_us = to_us(durations_ns[(durations_ns.len() as f64 * 0.99) as usize]);
```

#### 3.1.3 `budget_compliance.rs` (653 行)

**预算层级定义**:
```rust
const N_ITER: usize = 100;  // 每测试 100 次迭代

fn measure_and_check(
    module: &'static str,
    tier: &'static str,
    budget_ms: f64,          // L=2.0, S=5.0, H=10.0
    mut body: impl FnMut(usize),
) -> BudgetResult {
    // 预热: 10 次
    for i in 0..10 { body(i); }
    
    // 测量: 100 次，计算 p99
    let p99_idx = (durations.len() as f64 * 0.99) as usize;
    let p99_us = durations[p99_idx.min(durations.len() - 1)];
    let pass = p99_us / 1000.0 < budget_ms;  // p99 必须低于预算
}
```

### 3.2 关键数据结构

#### 3.2.1 共享工具类型 (`vendor_common.rs`)

**CircularBuffer** - 固定大小循环缓冲区:
```rust
pub struct CircularBuffer<const N: usize> {
    buf: [f32; N],
    head: usize,
    len: usize,
}
// 支持: push, get, latest, copy_recent, clear
```

**Ema** - 指数移动平均:
```rust
pub struct Ema {
    pub value: f32,
    alpha: f32,           // 平滑因子
    initialized: bool,
}
// 更新公式: value = alpha * sample + (1 - alpha) * value
```

**WelfordStats** - 在线均值/方差统计:
```rust
pub struct WelfordStats {
    count: u32,
    mean: f32,
    m2: f32,              // 方差计算中间值
}
// 单次遍历算法，O(1) 内存
```

**DTW (Dynamic Time Warping)**:
```rust
pub const DTW_MAX_LEN: usize = 64;
pub fn dtw_distance(a: &[f32], b: &[f32]) -> f32;
pub fn dtw_distance_banded(a: &[f32], b: &[f32], band: usize) -> f32;  // Sakoe-Chiba 约束
```

**FixedPriorityQueue** - 固定容量最大堆:
```rust
pub struct FixedPriorityQueue<const CAP: usize> {
    scores: [f32; CAP],
    ids: [u16; CAP],
    len: usize,
}
// 用于 Top-K 选择，容量上限 16
```

#### 3.2.2 模块特定数据结构

**CoherenceGate** (`sig_coherence_gate.rs`):
```rust
pub struct CoherenceGate {
    prev_phases: [f32; 32],
    stats: WelfordStats,
    initial_variance: f32,
    variance_captured: bool,
    gate: GateDecision,           // Accept/PredictOnly/Reject/Recalibrate
    low_count: u8,                // 降级计数器
    high_count: u8,               // 恢复计数器
    last_coherence: f32,
    last_zscore: f32,
}
// 阈值: HIGH=0.75, LOW=0.40, DEGRADE_COUNT=5, RECOVER_COUNT=10
```

**FlashAttention** (`sig_flash_attention.rs`):
```rust
pub struct FlashAttention {
    prev_group_phases: [f32; 8],   // 8 组子载波
    attention_weights: [f32; 8],
    smoothed_entropy: f32,
    last_peak: usize,
    last_centroid: f32,
}
// 分块计算，Q*K/sqrt(d) 注意力评分，softmax 归一化
```

**MicroHnsw** (`spt_micro_hnsw.rs`):
```rust
const MAX_VECTORS: usize = 64;
const DIM: usize = 8;
const MAX_NEIGHBORS: usize = 4;

struct HnswNode {
    vec: [f32; DIM],
    neighbors: [u8; MAX_NEIGHBORS],  // 邻居索引
    n_neighbors: u8,
    label: u8,
}

pub struct MicroHnsw {
    nodes: [HnswNode; MAX_VECTORS],
    n_vectors: usize,
    entry_point: usize,
    last_nearest: usize,
    last_distance: f32,
}
// 束搜索: BEAM_WIDTH=4, MAX_HOPS=8
```

**EwcLifelong** (`lrn_ewc_lifelong.rs`):
```rust
const N_PARAMS: usize = 32;       // 8 input × 4 output
const N_INPUT: usize = 8;
const N_OUTPUT: usize = 4;
const LAMBDA: f32 = 1000.0;       // EWC 正则化强度
const EPSILON: f32 = 0.01;        // 有限差分梯度估计

pub struct EwcLifelong {
    params: [f32; N_PARAMS],
    fisher: [f32; N_PARAMS],       // Fisher Information 对角线
    theta_star: [f32; N_PARAMS],   // 前一任务参数快照
    grad_accum: [f32; N_PARAMS],
    task_count: u8,
    stable_frames: u32,            // 连续稳定帧计数
    param_cursor: usize,           // 轮询参数索引
}
// 任务边界: STABLE_FRAMES_THRESHOLD=100, STABLE_LOSS_THRESHOLD=0.1
```

### 3.3 关键算法流程

#### 3.3.1 相干门控算法 (CoherenceGate)

```
输入: phases[0..n_sc]  当前帧相位
输出: GateDecision, coherence_score

1. 计算相位差 delta[i] = phases[i] - prev_phases[i]
2. 构建单位相量: sum_re += cos(delta[i]), sum_im += sin(delta[i])
3. 相干分数: coherence = sqrt((sum_re/n)^2 + (sum_im/n)^2)  ∈ [0,1]
4. Welford 更新: 在线更新 coherence 的均值和方差
5. Z-score: zscore = (coherence - mean) / stddev
6. 滞后门控逻辑:
   - Accept → PredictOnly: 需要 5 帧低于 LOW_THRESHOLD
   - Reject/PredictOnly → Accept: 需要 10 帧高于 HIGH_THRESHOLD
   - Recalibrate: 方差漂移超过初始值 4 倍时触发
```

#### 3.3.2 Flash Attention 算法

```
输入: phases[0..n_sc], amplitudes[0..n_sc]
输出: attention_weights[0..8], entropy, centroid

1. 分 8 组计算 Q (当前相位均值) 和 V (幅度均值)
2. K = 上一帧的 Q
3. 注意力评分: scores[g] = Q[g] * K[g] / sqrt(8)
4. 数值稳定 softmax: exp(scores - max) / sum_exp
5. 熵计算: H = -sum(p * ln(p)), EMA 平滑
6. 质心: centroid = sum(g * weights[g])
```

#### 3.3.3 Micro-HNSW 搜索算法

```
输入: query[0..8]
输出: (nearest_index, distance)

1. 初始化束: beam[0] = (distance(entry_point, query), entry_point)
2. 标记 entry_point 已访问
3. 最多 MAX_HOPS=8 轮迭代:
   a. 对束中每个节点，遍历其邻居
   b. 计算 query 与邻居的距离
   c. 若距离小于束中最差值，插入束中（保持排序）
   d. 若无改进，提前终止
4. 返回束中最佳匹配
```

#### 3.3.4 EWC 终身学习算法

```
输入: features[0..8], target_zone
输出: events (loss, penalty, fisher_update...)

1. 前向传播: output[o] = sum(params[o*8+i] * features[i])
2. MSE 损失: L_current = sum((predicted - one_hot(target))^2) / 4
3. EWC 惩罚: L_ewc = (lambda/2) * sum(F_i * (theta_i - theta_i*)^2)
4. 总损失: L_total = L_current + L_ewc
5. 有限差分梯度估计（轮询 PARAMS_PER_FRAME=4 个参数）:
   grad = (loss(theta + epsilon) - loss(theta)) / epsilon
6. 梯度下降: theta -= lr * (grad_mse + grad_ewc)
7. Fisher 累积: F_i = alpha * grad^2 + (1-alpha) * F_i
8. 任务边界检测: 若连续 100 帧 loss < 0.1，提交任务
   - 快照参数到 theta_star
   - 更新 Fisher 对角线
```

### 3.4 事件系统协议

**事件类型常量** (`lib.rs` 中 `event_types` 模块):

```rust
// 事件 ID 分配策略 (ADR-041):
// 0-99:    Core (gesture, coherence, anomaly)
// 100-199: Medical
// 200-299: Security
// 300-399: Smart Building
// 400-499: Retail
// 500-599: Industrial
// 600-699: Exotic
// 700-729: Signal Intelligence
// 730-759: Adaptive Learning
// 760-789: Spatial Reasoning
// 790-819: Temporal Analysis
// 820-849: AI Security
// 850-879: Quantum-Inspired
// 880-899: Autonomous Systems

// 示例事件:
pub const GATE_DECISION: i32 = 710;
pub const SIG_COHERENCE_SCORE: i32 = 711;
pub const RECALIBRATE_NEEDED: i32 = 712;
pub const ATTENTION_PEAK_SC: i32 = 700;
pub const NEAREST_MATCH_ID: i32 = 765;
pub const KNOWLEDGE_RETAINED: i32 = 745;
```

**事件返回模式**:
```rust
// 所有模块统一返回 &[(i32, f32)] 事件列表
pub fn process_frame(&mut self, ...) -> &[(i32, f32)] {
    static mut EVENTS: [(i32, f32); N] = [(0, 0.0); N];
    // ... 计算 ...
    unsafe { EVENTS[0] = (EVENT_TYPE, value); }
    unsafe { &EVENTS[..n_ev] }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/tests/
├── budget_compliance.rs      (653 行)  - 预算合规测试
├── vendor_modules_test.rs    (1180 行) - 功能集成测试
└── vendor_modules_bench.rs   (363 行)  - 性能基准测试
```

### 4.2 被测模块源码路径

```
src/
├── lib.rs                          # 模块导出、事件类型定义、FFI 绑定
├── vendor_common.rs                # 共享工具类型 (CircularBuffer, EMA, DTW 等)
│
├── sig_coherence_gate.rs           # 相干门控 (L, 710-712)
├── sig_flash_attention.rs          # Flash Attention (S, 700-702)
├── sig_sparse_recovery.rs          # 稀疏恢复 (H, 715-717)
├── sig_temporal_compress.rs        # 时序压缩 (S, 705-707)
├── sig_optimal_transport.rs        # 最优传输 (S, 725-727)
├── sig_mincut_person_match.rs      # 最小割匹配 (H, 720-722)
│
├── lrn_dtw_gesture_learn.rs        # DTW 手势学习 (H, 730-733)
├── lrn_anomaly_attractor.rs        # 吸引子检测 (S, 735-738)
├── lrn_meta_adapt.rs               # 元学习适配 (S, 740-743)
├── lrn_ewc_lifelong.rs             # EWC 终身学习 (L, 745-748)
│
├── spt_micro_hnsw.rs               # Micro-HNSW (S, 765-768)
├── spt_pagerank_influence.rs       # PageRank 影响力 (S, 760-762)
├── spt_spiking_tracker.rs          # 脉冲跟踪器 (S, 770-773)
│
├── tmp_pattern_sequence.rs         # 模式序列 (L, 790-793)
├── tmp_temporal_logic_guard.rs     # 时序逻辑守卫 (L, 795-797)
├── tmp_goap_autonomy.rs            # GOAP 规划 (S, 800-803)
│
├── ais_prompt_shield.rs            # 提示防护 (S, 820-823)
├── ais_behavioral_profiler.rs      # 行为画像 (S, 825-828)
│
├── qnt_quantum_coherence.rs        # 量子相干 (H, 850-852)
├── qnt_interference_search.rs      # 干涉搜索 (H, 855-857)
│
├── aut_psycho_symbolic.rs          # 心理符号 (H, 880-883)
├── aut_self_healing_mesh.rs        # 自愈合网格 (S, 885-888)
│
├── exo_time_crystal.rs             # 时间晶体 (H, 680-682)
└── exo_hyperbolic_space.rs         # 双曲空间 (S, 685-687)
```

### 4.3 关键测试代码路径

**初始化验证路径**:
```rust
// vendor_modules_test.rs:140-145
#[test]
fn sig_coherence_gate_init() {
    let gate = CoherenceGate::new();
    assert_eq!(gate.frame_count(), 0);
    assert_eq!(gate.gate(), GateDecision::Accept);
}
```

**功能验证路径**:
```rust
// vendor_modules_test.rs:147-160
#[test]
fn sig_coherence_gate_accepts_coherent_signal() {
    let mut gate = CoherenceGate::new();
    let phases = coherent_phases(16, 0.5);  // 生成相干相位
    for _ in 0..50 {
        gate.process_frame(&phases);
    }
    assert_eq!(gate.gate(), GateDecision::Accept);
    assert!(gate.coherence() > 0.7);
}
```

**性能测量路径**:
```rust
// vendor_modules_bench.rs:94-124
fn bench_module(name: &'static str, tier: &'static str, mut body: impl FnMut(usize)) -> BenchResult {
    // 预热 50 次
    for i in 0..50 { body(i); }
    
    // 1000 次迭代测量
    let mut durations_ns: Vec<u128> = Vec::with_capacity(BENCH_ITERS);
    for i in 0..BENCH_ITERS {
        let t0 = Instant::now();
        body(50 + i);
        durations_ns.push(t0.elapsed().as_nanos());
    }
    
    // 计算统计量
    durations_ns.sort();
    let mean_us = durations_ns.iter().sum::<u128>() as f64 / durations_ns.len() as f64 / 1000.0;
    let p99_us = to_us(durations_ns[(durations_ns.len() as f64 * 0.99) as usize]);
    
    BenchResult { name, tier, mean_us, p99_us, ... }
}
```

**预算检查路径**:
```rust
// budget_compliance.rs:87-113
fn measure_and_check(
    module: &'static str,
    tier: &'static str,
    budget_ms: f64,
    mut body: impl FnMut(usize),
) -> BudgetResult {
    // 预热 10 次
    for i in 0..10 { body(i); }
    
    // 100 次测量
    let mut durations = Vec::with_capacity(N_ITER);
    for i in 0..N_ITER {
        let t0 = Instant::now();
        body(10 + i);
        durations.push(t0.elapsed().as_nanos() as f64 / 1000.0); // 微秒
    }
    
    durations.sort_by(|a, b| a.partial_cmp(b).unwrap());
    let p99_us = durations[(durations.len() as f64 * 0.99) as usize];
    let pass = p99_us / 1000.0 < budget_ms;  // p99 必须低于预算
    
    BudgetResult { module, tier, budget_ms, p99_us, pass, ... }
}
```

**交叉模块测试路径**:
```rust
// vendor_modules_test.rs:1120-1135
#[test]
fn cross_module_coherence_gate_feeds_attractor() {
    let mut gate = CoherenceGate::new();
    let mut attractor = AttractorDetector::new();
    
    for i in 0..220 {
        let tiny = (i as f32) * 1e-5;
        let phases: Vec<f32> = (0..16).map(|_| 0.3 + tiny).collect();
        let amps: Vec<f32> = (0..8).map(|_| 1.0 + tiny).collect();
        gate.process_frame(&phases);
        let coh = gate.coherence();
        attractor.process_frame(&phases[..8], &amps, coh);  // 模块间数据流
    }
    assert!(attractor.is_initialized());
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖 | 路径 | 用途 |
|------|------|------|
| `wifi-densepose-wasm-edge` | `crate` 自身 | 被测模块 |
| `vendor_common` | `src/vendor_common.rs` | 共享工具类型 |
| `libm` | Cargo.toml | no_std 数学函数 (sinf, cosf, sqrtf, expf, logf) |

### 5.2 Cargo.toml 配置

```toml
[package]
name = "wifi-densepose-wasm-edge"
version = "0.3.0"
edition = "2021"

[lib]
crate-type = ["cdylib", "rlib"]    # WASM cdylib + 测试用 rlib

[dependencies]
libm = "0.2"                        # no_std 数学
sha2 = { version = "0.10", optional = true, default-features = false }

[features]
default = ["default-pipeline"]
std = ["sha2/std"]                  # 测试时启用 std

[profile.release]
opt-level = "s"                     # 优化大小
lto = true
codegen-units = 1
panic = "abort"
strip = true
```

### 5.3 测试运行命令

```bash
# 功能测试
cargo test -p wifi-densepose-wasm-edge --features std -- --nocapture

# 性能基准 (release 模式)
cargo test -p wifi-densepose-wasm-edge --features std --test vendor_modules_bench --release -- --nocapture

# 预算合规测试
cargo test -p wifi-densepose-wasm-edge --features std --test budget_compliance -- --nocapture

# 单个模块测试
cargo test -p wifi-densepose-wasm-edge --features std sig_coherence_gate
```

### 5.4 FFI 与 Host API

**WASM 导入函数** (ESP32 固件提供):
```rust
#[link(wasm_import_module = "csi")]
extern "C" {
    #[link_name = "csi_get_phase"]
    pub fn host_get_phase(subcarrier: i32) -> f32;
    
    #[link_name = "csi_get_amplitude"]
    pub fn host_get_amplitude(subcarrier: i32) -> f32;
    
    #[link_name = "csi_emit_event"]
    pub fn host_emit_event(event_type: i32, value: f32);
    
    // ... 其他 CSI 数据获取函数
}
```

**WASM 导出函数** (模块生命周期):
```rust
#[no_mangle]
pub extern "C" fn on_init() { ... }

#[no_mangle]
pub extern "C" fn on_frame(n_subcarriers: i32) { ... }

#[no_mangle]
pub extern "C" fn on_timer() { ... }
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖风险

| 风险项 | 严重程度 | 说明 |
|--------|----------|------|
| 固定种子随机数据 | 中 | `synthetic_phases/amplitudes` 使用 LCG 伪随机，可能无法覆盖所有边界条件 |
| 单线程测试 | 低 | 未测试 WASM 多实例并发场景 |
| 无实际 CSI 数据 | 中 | 仅使用合成数据，未验证真实 WiFi CSI 数据 |
| 内存使用未测试 | 中 | 未验证 24 模块同时运行时的栈/堆使用 |

#### 6.1.2 性能测试局限

```rust
// 当前性能测试仅测量单次调用，未考虑:
// 1. 缓存效应 (连续帧间的数据局部性)
// 2. 模块级联开销 (24 模块串联执行)
// 3. WASM3 解释器开销
// 4. ESP32-S3 实际硬件性能差异
```

#### 6.1.3 数值稳定性风险

```rust
// sig_coherence_gate.rs:129
let coherence = sqrtf((sum_re / n) * (sum_re / n) + (sum_im / n) * (sum_im / n));
// 当 n_sc 很大时，sum_re/n 可能下溢

// lrn_ewc_lifelong.rs:317
let grad = (perturbed_loss - base_loss) / EPSILON;
// 有限差分梯度估计对 EPSILON 敏感
```

### 6.2 边界条件

#### 6.2.1 输入边界

| 模块 | 最小输入 | 最大输入 | 边界处理 |
|------|----------|----------|----------|
| CoherenceGate | 2 subcarriers | 32 subcarriers | n_sc < 2 返回空 |
| FlashAttention | 8 subcarriers | 32 subcarriers | n_sc < N_GROUPS 返回空 |
| MicroHnsw | 1 vector | 64 vectors | 满时 insert 返回 None |
| EwcLifelong | 8 features | 8 features | features.len() < 8 返回空 |

#### 6.2.2 数值边界

```rust
// DTW 最大序列长度
pub const DTW_MAX_LEN: usize = 64;
// 超出返回 f32::MAX

// MicroHnsw 匹配阈值
const MATCH_THRESHOLD: f32 = 2.0;
// 距离超过此值标记为 CLASS_UNKNOWN (255)

// EWC 最大任务数
const MAX_TASKS: u8 = 32;
// 达到后不再学习新任务
```

### 6.3 改进建议

#### 6.3.1 测试增强

1. **模糊测试集成**:
```rust
// 建议添加 cargo-fuzz 测试
fuzz_target!(|data: &[f8]| {
    let mut gate = CoherenceGate::new();
    if let Some(phases) = decode_phases(data) {
        gate.process_frame(&phases);  // 不应 panic
    }
});
```

2. **真实数据测试**:
```rust
// 建议添加 CSI 录播数据测试
#[test]
fn test_with_recorded_csi() {
    let csi_data = include_bytes!("testdata/csi_capture.bin");
    // 验证模块在真实数据上的表现
}
```

3. **内存使用测试**:
```rust
// 建议添加栈深度测试
#[test]
fn test_stack_usage() {
    // 使用 -Z stack-sizes 或自定义分配器测量
    assert!(max_stack_usage() < 16_000);  // 16KB 限制
}
```

#### 6.3.2 性能优化

1. **向量化**:
```rust
// 当前: 标量循环计算
// 建议: 使用 SIMD (若目标支持) 或自动向量化提示
#[repr(align(16))]
struct AlignedF32([f32; 8]);
```

2. **查找表优化**:
```rust
// 当前: libm::sinf/cosf 每次调用
// 建议: 小角度使用泰勒展开或查找表
const SIN_LUT: [f32; 256] = include!("sin_lut.inc");
```

#### 6.3.3 代码质量

1. **unsafe 代码审计**:
```rust
// 当前多处使用 static mut EVENTS
// 建议: 使用 UnsafeCell 或重构为安全抽象
use core::cell::UnsafeCell;
struct EventBuffer(UnsafeCell<[(i32, f32); 4]>);
```

2. **错误处理增强**:
```rust
// 当前: 输入不足时静默返回空切片
// 建议: 使用 Result 类型显式错误传播
pub fn process_frame(&mut self, phases: &[f32]) -> Result<&[(i32, f32)], Error> {
    if phases.len() < 2 { return Err(Error::InsufficientSubcarriers); }
    // ...
}
```

#### 6.3.4 文档改进

1. **算法复杂度标注**:
```rust
/// Micro-HNSW 搜索
/// 
/// # Complexity
/// - 时间: O(MAX_HOPS * BEAM_WIDTH * MAX_NEIGHBORS) = O(8 * 4 * 4) = O(128)
/// - 空间: O(MAX_VECTORS * (DIM + MAX_NEIGHBORS)) = O(64 * 12) = O(768) bytes
pub fn search(&self, query: &[f32]) -> (usize, f32) { ... }
```

2. **事件序列文档**:
```rust
/// # Event Sequence
/// 1. First frame: returns &[] (initialization)
/// 2. Subsequent frames: returns [(EVENT_GATE_DECISION, f32), (EVENT_COHERENCE_SCORE, f32)]
/// 3. On recalibrate: adds (EVENT_RECALIBRATE_NEEDED, variance)
pub fn process_frame(&mut self, phases: &[f32]) -> &[(i32, f32)] { ... }
```

---

## 7. 总结

`wifi-densepose-wasm-edge/tests` 目录提供了一个**全面、系统、分层**的测试套件，覆盖 24 个 WASM 边缘计算模块的功能正确性、性能基准和预算合规性。测试设计遵循以下原则：

1. **模块化**: 每个模块独立测试，便于定位问题
2. **可重复**: 使用确定性合成数据，确保结果可复现
3. **统计严谨**: 使用 p99 分位数评估性能，而非平均值
4. **预算导向**: 严格遵循 ADR-041 的 L/S/H 预算层级
5. **交叉验证**: 包含模块间集成测试，验证协同工作能力

**关键指标**:
- 测试总数: 75+ (功能) + 24 (性能) + 24 (预算) = **123+ 测试用例**
- 代码覆盖率: 24/24 模块 (100% 模块覆盖)
- 性能预算: L<2ms, S<5ms, H<10ms (p99)
- 目标平台: ESP32-S3 + WASM3 解释器

---

*文档结束*
