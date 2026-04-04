# vendor_modules_bench.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`vendor_modules_bench.rs` 是 WiFi-DensePose WASM Edge 模块的基准性能测试套件，属于 ADR-041 架构中的 Category 7（测试与验证）。该文件提供基于 Criterion 风格的基准测试框架，用于在稳定版 Rust 上测量 24 个 WASM 供应商模块的吞吐量和延迟指标。

### 1.2 核心职责
- **吞吐量测量**：计算每个模块每秒可处理的帧数 (FPS)
- **延迟分布分析**：提供 mean、p50、p95、p99 多维度延迟指标
- **20Hz 余量评估**：计算在 20Hz 帧率下的处理余量 (headroom)
- **性能回归检测**：通过基准数据对比发现性能退化

### 1.3 与 budget_compliance.rs 的区别

| 维度 | budget_compliance.rs | vendor_modules_bench.rs |
|------|---------------------|------------------------|
| **主要目标** | 验证 P99 < 预算 | 全面性能画像 |
| **迭代次数** | 100 次 | 1000 次 |
| **输出指标** | P99 + 布尔结果 | 多百分位 + FPS + 余量 |
| **测试模式** | 独立测试函数 | 统一汇总测试 |
| **预热阶段** | 10 次 | 50 次 |
| **适用场景** | CI 门禁 | 性能调优分析 |

---

## 2. 功能点目的

### 2.1 基准测试指标定义

```rust
struct BenchResult {
    name: &'static str,           // 模块名称
    tier: &'static str,           // 预算等级 (L/S/H)
    total_ns: u128,              // 总耗时（纳秒）
    iters: usize,                // 迭代次数
    mean_us: f64,                // 平均延迟（微秒）
    p50_us: f64,                 // P50 延迟（微秒）
    p95_us: f64,                 // P95 延迟（微秒）
    p99_us: f64,                 // P99 延迟（微秒）
    fps_at_20hz_headroom: f64,   // 20Hz 余量倍数
}
```

### 2.2 20Hz 余量计算

```rust
// 在 20Hz (50ms/帧) 下，计算预算余量
let budget_us = match tier {
    "L" => 2000.0,   // 2ms = 4% of 50ms
    "S" => 5000.0,   // 5ms = 10% of 50ms
    "H" => 10000.0,  // 10ms = 20% of 50ms
    _ => 10000.0,
};
let fps_headroom = budget_us / p99_us;
// fps_headroom > 1.0 表示可以在 20Hz 下实时处理
```

### 2.3 测试覆盖范围

与 `budget_compliance.rs` 相同，覆盖 24 个供应商模块：

```
信号智能 (6) → sig_*
自适应学习 (4) → lrn_*
空间推理 (3) → spt_*
时序分析 (3) → tmp_*
AI 安全 (2) → ais_*
量子启发 (2) → qnt_*
自主系统 (2) → aut_*
奇异研究 (2) → exo_*
```

---

## 3. 具体技术实现

### 3.1 核心基准函数

```rust
const BENCH_ITERS: usize = 1000;

fn bench_module(
    name: &'static str,
    tier: &'static str,
    mut body: impl FnMut(usize)
) -> BenchResult {
    // 1. 预热阶段 (50 次迭代)
    for i in 0..50 { body(i); }

    // 2. 正式测量 (1000 次迭代)
    let mut durations_ns: Vec<u128> = Vec::with_capacity(BENCH_ITERS);
    let start = Instant::now();
    for i in 0..BENCH_ITERS {
        let t0 = Instant::now();
        body(50 + i);
        durations_ns.push(t0.elapsed().as_nanos());
    }
    let total_ns = start.elapsed().as_nanos();

    // 3. 统计计算
    durations_ns.sort();
    let to_us = |ns: u128| ns as f64 / 1000.0;
    let mean_us = durations_ns.iter().sum::<u128>() as f64 
                  / durations_ns.len() as f64 / 1000.0;
    let p50_us = to_us(durations_ns[durations_ns.len() / 2]);
    let p95_us = to_us(durations_ns[(durations_ns.len() as f64 * 0.95) as usize]);
    let p99_us = to_us(durations_ns[(durations_ns.len() as f64 * 0.99) as usize]);

    // 4. 计算 20Hz 余量
    let budget_us = match tier {
        "L" => 2000.0, "S" => 5000.0, "H" => 10000.0, _ => 10000.0,
    };
    let fps_headroom = budget_us / p99_us;

    BenchResult { name, tier, total_ns, iters: BENCH_ITERS, 
                  mean_us, p50_us, p95_us, p99_us, fps_at_20hz_headroom: fps_headroom }
}
```

### 3.2 结果表格输出

```rust
fn print_bench_table(results: &[BenchResult]) {
    eprintln!();
    eprintln!("  {:<36} {:>4} {:>10} {:>10} {:>10} {:>10} {:>8}",
        "Module", "Tier", "mean(us)", "p50(us)", "p95(us)", "p99(us)", "headroom");
    eprintln!("  {:-<36} {:-<4} {:-<10} {:-<10} {:-<10} {:-<10} {:-<8}",
        "", "", "", "", "", "", "");
    for r in results {
        eprintln!("  {:<36} {:>4} {:>10.1} {:>10.1} {:>10.1} {:>10.1} {:>7.0}x",
            r.name, r.tier, r.mean_us, r.p50_us, r.p95_us, r.p99_us, r.fps_at_20hz_headroom);
    }
    eprintln!();
}
```

### 3.3 汇总统计

```rust
// 计算聚合统计
let total_us: f64 = results.iter().map(|r| r.mean_us).sum();
let slowest = results.iter().max_by(|a, b| a.p99_us.partial_cmp(&b.p99_us).unwrap()).unwrap();
let fastest = results.iter().min_by(|a, b| a.p99_us.partial_cmp(&b.p99_us).unwrap()).unwrap();
let all_pass = results.iter().all(|r| {
    let budget = match r.tier { "L" => 2000.0, "S" => 5000.0, _ => 10000.0 };
    r.p99_us < budget
});

eprintln!("  Aggregate per-frame (all 24 modules): {:.1}us mean", total_us);
eprintln!("  Fastest: {} at {:.1}us p99", fastest.name, fastest.p99_us);
eprintln!("  Slowest: {} at {:.1}us p99", slowest.name, slowest.p99_us);
eprintln!("  All within budget: {}", if all_pass { "YES" } else { "NO" });
```

### 3.4 模块分组测试模式

```rust
#[test]
fn bench_all_24_vendor_modules() {
    eprintln!("\n========== VENDOR MODULE BENCHMARKS (1000 iterations) ==========");
    let mut results = Vec::new();

    // --- Signal Intelligence (6 modules) ---
    {
        let mut m = CoherenceGate::new();
        results.push(bench_module("sig_coherence_gate", "L", |i| {
            let p = synthetic_phases(32, 1000 + i as u32);
            m.process_frame(&p);
        }));
    }
    // ... 其他 5 个信号模块

    // --- Adaptive Learning (4 modules) ---
    // ...

    // --- Spatial Reasoning (3 modules) ---
    // ...

    // --- Temporal Analysis (3 modules) ---
    // ...

    // --- AI Security (2 modules) ---
    // ...

    // --- Quantum-Inspired (2 modules) ---
    // ...

    // --- Autonomous Systems (2 modules) ---
    // ...

    // --- Exotic / Research (2 modules) ---
    // ...

    // 输出结果
    print_bench_table(&results);
    // 汇总统计...
    assert!(all_pass, "One or more modules exceeded their budget tier");
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件结构

```
vendor_modules_bench.rs
├── 常量定义
│   ├── BENCH_ITERS = 1000
│   └── synthetic_phases/synthetic_amplitudes
├── 数据结构
│   └── BenchResult
├── 核心函数
│   ├── bench_module()      // 主测量函数
│   └── print_bench_table() // 表格输出
└── 测试函数
    └── bench_all_24_vendor_modules() // 汇总测试
```

### 4.2 关键代码路径

| 路径 | 行号 | 功能描述 |
|------|------|----------|
| `bench_module` | 94-124 | 核心基准测量函数 |
| `print_bench_table` | 126-137 | 格式化表格输出 |
| `bench_all_24_vendor_modules` | 143-363 | 主测试函数 |
| `synthetic_phases` | 61-69 | 相位数据生成 |
| `synthetic_amplitudes` | 71-79 | 幅度数据生成 |

### 4.3 被测模块映射

| 模块类别 | 模块数量 | 源文件路径 |
|----------|----------|------------|
| Signal Intelligence | 6 | `src/sig_*.rs` |
| Adaptive Learning | 4 | `src/lrn_*.rs` |
| Spatial Reasoning | 3 | `src/spt_*.rs` |
| Temporal Analysis | 3 | `src/tmp_*.rs` |
| AI Security | 2 | `src/ais_*.rs` |
| Quantum-Inspired | 2 | `src/qnt_*.rs` |
| Autonomous Systems | 2 | `src/aut_*.rs` |
| Exotic/Research | 2 | `src/exo_*.rs` |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```toml
[dependencies]
libm = "0.2"  # no_std 数学库
```

### 5.2 编译配置

```bash
# 标准测试（调试模式）
cargo test -p wifi-densepose-wasm-edge --features std \
  --test vendor_modules_bench -- --nocapture

# 发布模式（推荐，更接近实际性能）
cargo test -p wifi-densepose-wasm-edge --features std \
  --test vendor_modules_bench --release -- --nocapture
```

### 5.3 与 Criterion 的关系

```rust
// 文件头部注释说明：
// "Since #![feature(test)] requires nightly, we use a lightweight custom
//  benchmarking harness that works on stable Rust."
//
// 设计决策：
// 1. 不使用 nightly 特性，保持 stable Rust 兼容
// 2. 不引入 Criterion 依赖，减少编译时间
// 3. 自定义 harness 更轻量，适合嵌入式 WASM 场景
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **主机偏差** | 高 | x86_64 与 ESP32 性能差异大 | 添加 QEMu 模拟测试 |
| **编译器优化差异** | 中 | debug/release 模式差异显著 | 强制使用 --release |
| **单线程测量** | 中 | 未考虑并发影响 | 添加并发测试模式 |
| **数据缓存效应** | 低 | 连续测试可能受益于缓存 | 添加缓存刷新 |

### 6.2 边界条件

```rust
// 1. 最小子载波数检查（各模块不同）
if n_sc < N_GROUPS { return &[]; }  // FlashAttention
if n_sc < 4 { return &[]; }         // SparseRecovery
if n_sc < FEAT_DIM { return &[]; }  // PersonMatcher

// 2. 最大迭代限制（ISTA）
const MAX_ITERATIONS: usize = 10;    // SparseRecovery

// 3. 缓冲区容量限制
const MAX_VECTORS: usize = 64;       // MicroHnsw
const MAX_TEMPLATES: usize = 16;     // GestureLearner
```

### 6.3 改进建议

#### 短期（1-2 周）

1. **添加 JSON 输出格式**
   ```rust
   #[derive(Serialize)]
   struct BenchReport {
       timestamp: String,
       git_commit: String,
       results: Vec<BenchResult>,
   }
   ```

2. **历史趋势追踪**
   ```rust
   fn compare_with_baseline(current: &[BenchResult]) -> RegressionReport {
       let baseline = load_baseline("bench_baseline.json");
       // 检测 >10% 的退化
   }
   ```

3. **添加置信区间**
   ```rust
   struct BenchResult {
       // ... 现有字段
       ci_lower: f64,  // 95% 置信区间下限
       ci_upper: f64,  // 95% 置信区间上限
   }
   ```

#### 中期（1-2 月）

4. **多平台基准**
   ```rust
   #[cfg(target_arch = "x86_64")]
   const PLATFORM: &str = "x86_64";
   
   #[cfg(target_arch = "aarch64")]
   const PLATFORM: &str = "ARM64";
   
   // ESP32 通过交叉编译测试
   ```

5. **内存分配追踪**
   ```rust
   #[cfg(feature = "alloc-tracking")]
   static ALLOC_COUNT: AtomicUsize = AtomicUsize::new(0);
   ```

6. **能耗估算模型**
   ```rust
   fn estimate_energy_consumption(result: &BenchResult) -> MilliwattHours {
       // 基于 ESP32-S3 功耗曲线
   }
   ```

#### 长期（3-6 月）

7. **自动化性能报告**
   ```yaml
   # .github/workflows/perf.yml
   - name: Run benchmarks
     run: cargo test --test vendor_modules_bench --release
   - name: Upload to Grafana
     run: ./scripts/upload_metrics.py
   ```

8. **A/B 测试框架**
   ```rust
   fn compare_implementations<A, B>(
       name_a: &str, impl_a: A,
       name_b: &str, impl_b: B,
   ) -> ComparisonResult
   where A: FnMut(), B: FnMut()
   ```

### 6.4 与 budget_compliance.rs 的协同优化

```rust
// 建议：合并共享代码到 test_common 模块
// tests/
// ├── budget_compliance.rs
// ├── vendor_modules_bench.rs
// └── test_common/
//     ├── mod.rs          // 共享的数据生成器
//     ├── synthetic_data.rs
//     └── measurements.rs
```

---

## 7. 附录

### 7.1 预期输出示例

```
========== VENDOR MODULE BENCHMARKS (1000 iterations) ==========

  Module                               Tier   mean(us)    p50(us)    p95(us)    p99(us) headroom
  ------------------------------------ ---- ---------- ---------- ---------- ---------- --------
  sig_coherence_gate                      L       85.2       82.1       98.5      112.4       18x
  sig_flash_attention                     S      234.1      228.3      267.8      289.3       17x
  sig_sparse_recovery                     H      567.8      545.6      623.4      678.9       15x
  sig_temporal_compress                   S      178.3      172.4      201.2      223.4       22x
  sig_optimal_transport                   S      312.5      301.2      356.7      389.1       13x
  sig_mincut_person_match                 H      445.6      428.9      489.0      523.4       19x
  lrn_dtw_gesture_learn                   H      678.9      652.3      734.5      789.0       13x
  lrn_anomaly_attractor                   S      267.4      258.9      301.2      334.5       15x
  lrn_meta_adapt                          S       45.6       43.2       51.2       56.7       88x
  lrn_ewc_lifelong                        L      123.4      118.9      142.3      156.7       13x
  spt_micro_hnsw                          S      189.0      182.3      212.4      234.5       21x
  spt_pagerank_influence                  S      256.7      247.8      289.0      312.3       16x
  spt_spiking_tracker                     S      289.0      278.9      323.4      345.6       14x
  tmp_pattern_sequence                    L       67.8       65.4       78.9       89.0       22x
  tmp_temporal_logic_guard                L       34.5       33.1       40.2       45.6       44x
  tmp_goap_autonomy                       S      156.7      151.2      178.9      189.0       26x
  ais_prompt_shield                       S      234.5      226.7      267.8      289.0       17x
  ais_behavioral_profiler                 S      178.9      172.3      201.2      223.4       22x
  qnt_quantum_coherence                   H      523.4      501.2      567.8      612.3       16x
  qnt_interference_search                 H      445.6      428.9      489.0      534.5       19x
  aut_psycho_symbolic                     H      589.0      567.8      634.5      678.9       15x
  aut_self_healing_mesh                   S      145.6      140.2      167.8      178.9       28x
  exo_time_crystal                        H      412.3      396.7      445.6      489.0       20x
  exo_hyperbolic_space                    S      267.8      258.9      301.2      323.4       15x

  Aggregate per-frame (all 24 modules): 5123.4us mean
  Fastest: tmp_temporal_logic_guard at 45.6us p99
  Slowest: lrn_dtw_gesture_learn at 789.0us p99
  All within budget: YES
```

### 7.2 性能预算对照表

| 模块 | 等级 | 预算 | 典型 P99 | 余量 | 状态 |
|------|------|------|----------|------|------|
| tmp_temporal_logic_guard | L | 2ms | 45μs | 44x | ✅ 优秀 |
| lrn_meta_adapt | S | 5ms | 57μs | 88x | ✅ 优秀 |
| lrn_dtw_gesture_learn | H | 10ms | 789μs | 13x | ✅ 合格 |
| sig_sparse_recovery | H | 10ms | 679μs | 15x | ✅ 合格 |

### 7.3 相关文档

- ADR-041: Vendor Module Architecture
- ADR-040: WASM Edge Architecture  
- Rust Benchmarking Book: https://book.rust-lang.org/development/benchmarking.html
- WASM3 Performance Guide
