# budget_compliance.rs 研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/tests/budget_compliance.rs`
- **大小**: 23,299 bytes
- **所属 crate**: `wifi-densepose-wasm-edge`
- **ADR 参考**: ADR-041 (WASM Edge Vendor Modules)

---

## 1. 场景与职责

### 1.1 定位与目标

`budget_compliance.rs` 是 WiFi-DensePose Rust 移植版中 WASM Edge 模块的性能预算合规测试套件。该文件的核心职责是**验证全部 24 个 vendor-integrated WASM 模块是否满足 ADR-041 规定的实时性能预算**。

### 1.2 测试目标

| 预算等级 | 每帧处理时间上限 | 适用模块 |
|---------|----------------|---------|
| L (Lightweight) | < 2ms | 轻量级模块 |
| S (Standard) | < 5ms | 标准模块 |
| H (Heavy) | < 10ms | 计算密集型模块 |

### 1.3 部署场景

- **ESP32-S3 边缘设备**: 通过 WASM3 解释器运行
- **帧率要求**: ~20 Hz (50ms/帧)，模块处理必须留有足够余量
- **实时性**: 人体姿态检测、生命体征监测等场景要求低延迟响应

---

## 2. 功能点目的

### 2.1 核心功能

1. **性能基准测试**: 为每个模块建立 P99 延迟基准
2. **预算合规验证**: 确保模块在目标硬件上满足时间预算
3. **回归检测**: 代码变更后自动检测性能退化
4. **汇总报告**: 生成所有 24 个模块的合规性摘要

### 2.2 测试覆盖的 24 个模块

```
┌─────────────────────────────────────────────────────────────┐
│ 信号智能 (Signal Intelligence) - 6 个模块                    │
├─────────────────────────────────────────────────────────────┤
│ sig_coherence_gate (L)    │ 相位相干性门控                   │
│ sig_flash_attention (S)   │ 子载波注意力机制                 │
│ sig_sparse_recovery (H)   │ ISTA 稀疏恢复算法                │
│ sig_temporal_compress (S) │ 时序数据压缩                     │
│ sig_optimal_transport (S) │ 最优传输距离计算                 │
│ sig_mincut_person_match (H)│ 图割人员匹配                    │
├─────────────────────────────────────────────────────────────┤
│ 自适应学习 (Adaptive Learning) - 4 个模块                    │
├─────────────────────────────────────────────────────────────┤
│ lrn_dtw_gesture_learn (H) │ DTW 手势学习                     │
│ lrn_anomaly_attractor (S) │ 吸引子异常检测                   │
│ lrn_meta_adapt (S)        │ 元学习自适应                     │
│ lrn_ewc_lifelong (L)      │ EWC 终身学习                     │
├─────────────────────────────────────────────────────────────┤
│ 空间推理 (Spatial Reasoning) - 3 个模块                      │
├─────────────────────────────────────────────────────────────┤
│ spt_micro_hnsw (S)        │ 微型 HNSW 向量搜索               │
│ spt_pagerank_influence (S)│ PageRank 影响力分析              │
│ spt_spiking_tracker (S)   │ 脉冲神经网络跟踪                 │
├─────────────────────────────────────────────────────────────┤
│ 时序分析 (Temporal Analysis) - 3 个模块                      │
├─────────────────────────────────────────────────────────────┤
│ tmp_pattern_sequence (L)  │ 模式序列分析                     │
│ tmp_temporal_logic_guard (L)│ 时序逻辑守卫                   │
│ tmp_goap_autonomy (S)     │ GOAP 自主规划                    │
├─────────────────────────────────────────────────────────────┤
│ AI 安全 (AI Security) - 2 个模块                            │
├─────────────────────────────────────────────────────────────┤
│ ais_prompt_shield (S)     │ 提示注入防护                     │
│ ais_behavioral_profiler (S)│ 行为画像分析                    │
├─────────────────────────────────────────────────────────────┤
│ 量子启发 (Quantum-Inspired) - 2 个模块                       │
├─────────────────────────────────────────────────────────────┤
│ qnt_quantum_coherence (H) │ 量子相干性监测                   │
│ qnt_interference_search (H)│ 量子干涉搜索                    │
├─────────────────────────────────────────────────────────────┤
│ 自主系统 (Autonomous Systems) - 2 个模块                     │
├─────────────────────────────────────────────────────────────┤
│ aut_psycho_symbolic (H)   │ 心理符号推理                     │
│ aut_self_healing_mesh (S) │ 自愈合网格网络                   │
├─────────────────────────────────────────────────────────────┤
│  exotic/研究 (Exotic/Research) - 2 个模块                    │
├─────────────────────────────────────────────────────────────┤
│ exo_time_crystal (H)      │ 时间晶体检测                     │
│ exo_hyperbolic_space (S)  │ 双曲空间嵌入                     │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

```rust
/// 预算测试结果结构体
struct BudgetResult {
    module: &'static str,    // 模块名称
    tier: &'static str,      // 预算等级 (L/S/H)
    budget_ms: f64,          // 预算时间 (ms)
    mean_us: f64,            // 平均耗时 (μs)
    p99_us: f64,             // P99 耗时 (μs)
    max_us: f64,             // 最大耗时 (μs)
    pass: bool,              // 是否通过
}
```

### 3.2 测量流程

```rust
fn measure_and_check(
    module: &'static str,
    tier: &'static str,
    budget_ms: f64,
    mut body: impl FnMut(usize),  // 被测代码闭包
) -> BudgetResult {
    // 1. Warm up - 10 次预热迭代
    for i in 0..10 { body(i); }

    // 2. 正式测量 - 100 次迭代
    let mut durations = Vec::with_capacity(N_ITER);
    for i in 0..N_ITER {
        let t0 = Instant::now();
        body(10 + i);
        durations.push(t0.elapsed().as_nanos() as f64 / 1000.0); // 转 μs
    }

    // 3. 统计分析
    durations.sort_by(|a, b| a.partial_cmp(b).unwrap());
    let mean_us = durations.iter().sum::<f64>() / durations.len() as f64;
    let p99_idx = (durations.len() as f64 * 0.99) as usize;
    let p99_us = durations[p99_idx.min(durations.len() - 1)];
    let max_us = durations[durations.len() - 1];
    
    // 4. 预算合规判定 (P99 < budget)
    let pass = p99_us / 1000.0 < budget_ms;
    
    BudgetResult { module, tier, budget_ms, mean_us, p99_us, max_us, pass }
}
```

### 3.3 合成数据生成器

```rust
/// 线性同余生成器 (LCG) 生成合成相位数据
fn synthetic_phases(n: usize, seed: u32) -> Vec<f32> {
    let mut v = Vec::with_capacity(n);
    let mut s = seed;
    for _ in 0..n {
        // LCG: s = s * 1103515245 + 12345
        s = s.wrapping_mul(1103515245).wrapping_add(12345);
        // 映射到 [-π, π] 范围
        v.push(((s >> 16) as f32 / 32768.0) * 6.2832 - 3.1416);
    }
    v
}

/// 生成合成幅度数据 [0.1, 10.1]
fn synthetic_amplitudes(n: usize, seed: u32) -> Vec<f32> {
    let mut v = Vec::with_capacity(n);
    let mut s = seed;
    for _ in 0..n {
        s = s.wrapping_mul(1103515245).wrapping_add(12345);
        v.push(((s >> 16) as f32 / 32768.0) * 10.0 + 0.1);
    }
    v
}
```

### 3.4 测试模式

每个模块测试遵循统一模式：

```rust
#[test]
fn budget_sig_coherence_gate() {
    let mut m = CoherenceGate::new();
    let r = measure_and_check("sig_coherence_gate", "L", 2.0, |i| {
        let p = synthetic_phases(32, 1000 + i as u32);
        m.process_frame(&p);
    });
    print_result(&r);
    assert!(r.pass, "sig_coherence_gate p99={:.1}us exceeds L budget 2ms", r.p99_us);
}
```

### 3.5 汇总测试

`budget_summary_all_24_modules()` 函数：
- 顺序执行全部 24 个模块的基准测试
- 收集所有结果并生成格式化的合规报告
- 统计通过/失败数量
- 任一模块失败则断言失败

---

## 4. 关键代码路径与文件引用

### 4.1 被测模块源码

| 模块类别 | 源文件路径 |
|---------|-----------|
| sig_coherence_gate | `src/sig_coherence_gate.rs` |
| sig_flash_attention | `src/sig_flash_attention.rs` |
| sig_sparse_recovery | `src/sig_sparse_recovery.rs` |
| sig_temporal_compress | `src/sig_temporal_compress.rs` |
| sig_optimal_transport | `src/sig_optimal_transport.rs` |
| sig_mincut_person_match | `src/sig_mincut_person_match.rs` |
| lrn_dtw_gesture_learn | `src/lrn_dtw_gesture_learn.rs` |
| lrn_anomaly_attractor | `src/lrn_anomaly_attractor.rs` |
| lrn_meta_adapt | `src/lrn_meta_adapt.rs` |
| lrn_ewc_lifelong | `src/lrn_ewc_lifelong.rs` |
| spt_micro_hnsw | `src/spt_micro_hnsw.rs` |
| spt_pagerank_influence | `src/spt_pagerank_influence.rs` |
| spt_spiking_tracker | `src/spt_spiking_tracker.rs` |
| tmp_pattern_sequence | `src/tmp_pattern_sequence.rs` |
| tmp_temporal_logic_guard | `src/tmp_temporal_logic_guard.rs` |
| tmp_goap_autonomy | `src/tmp_goap_autonomy.rs` |
| ais_prompt_shield | `src/ais_prompt_shield.rs` |
| ais_behavioral_profiler | `src/ais_behavioral_profiler.rs` |
| qnt_quantum_coherence | `src/qnt_quantum_coherence.rs` |
| qnt_interference_search | `src/qnt_interference_search.rs` |
| aut_psycho_symbolic | `src/aut_psycho_symbolic.rs` |
| aut_self_healing_mesh | `src/aut_self_healing_mesh.rs` |
| exo_time_crystal | `src/exo_time_crystal.rs` |
| exo_hyperbolic_space | `src/exo_hyperbolic_space.rs` |

### 4.2 公共依赖

- **`src/vendor_common.rs`**: 共享类型和工具函数
- **`src/lib.rs`**: 模块导出和事件类型定义
- **`Cargo.toml`**: 依赖配置 (`libm`, `sha2`)

### 4.3 运行命令

```bash
# 运行所有预算合规测试
cargo test -p wifi-densepose-wasm-edge --features std --test budget_compliance -- --nocapture

# 运行单个模块测试
cargo test -p wifi-densepose-wasm-edge --features std --test budget_compliance budget_sig_coherence_gate -- --nocapture

# Release 模式 (推荐用于性能测试)
cargo test -p wifi-densepose-wasm-edge --features std --test budget_compliance --release -- --nocapture
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```rust
// 信号智能模块
use wifi_densepose_wasm_edge::sig_coherence_gate::CoherenceGate;
use wifi_densepose_wasm_edge::sig_flash_attention::FlashAttention;
use wifi_densepose_wasm_edge::sig_sparse_recovery::SparseRecovery;
// ... 其他 21 个模块
```

### 5.2 标准库依赖

- `std::time::Instant`: 高精度时间测量
- `std::vec::Vec`: 动态数组存储测量结果

### 5.3 外部 crate

- `libm`: 数学函数库 (在测试中使用 `libm::sinf`)

### 5.4 测试特性要求

必须启用 `std` feature 才能编译和运行测试：

```toml
[features]
std = ["sha2/std"]
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险项 | 严重程度 | 说明 |
|-------|---------|------|
| 合成数据代表性 | 中 | LCG 生成的合成数据可能无法代表真实 CSI 信号特征 |
| 单线程测量 | 低 | 未考虑多线程/并发场景下的性能表现 |
| 主机与目标差异 | 高 | x86_64 主机测试结果与 ESP32-S3 实际性能可能存在显著差异 |
| 静态缓冲区安全 | 低 | 使用 `static mut EVENTS` 存在潜在的线程安全问题 |

### 6.2 边界条件

1. **迭代次数**: `N_ITER = 100` 可能不足以获得稳定的 P99 估计
2. **预热次数**: 仅 10 次预热可能不足以稳定 CPU 缓存状态
3. **子载波数量**: 测试使用 8-32 子载波，实际 CSI 帧可能有不同配置
4. **内存分配**: 每次测试分配 `Vec`，可能影响测量精度

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增加迭代次数**: 
   ```rust
   const N_ITER: usize = 1000; // 从 100 增加到 1000
   ```

2. **添加更多百分位数统计**:
   ```rust
   let p50_idx = durations.len() / 2;
   let p95_idx = (durations.len() as f64 * 0.95) as usize;
   ```

3. **消除内存分配**:
   ```rust
   // 使用固定数组替代 Vec
   let mut durations = [0.0f64; N_ITER];
   ```

#### 6.3.2 中期改进

1. **添加目标硬件仿真**:
   - 使用 QEMU 模拟 ESP32-S3 进行交叉编译测试
   - 或添加基于时钟频率的缩放因子估计

2. **真实数据测试**:
   - 从实际 CSI 采集数据生成测试输入
   - 添加不同信噪比条件下的性能测试

3. **并发测试**:
   ```rust
   #[test]
   fn budget_concurrent_modules() {
       // 测试多个模块同时运行的资源竞争
   }
   ```

#### 6.3.3 长期改进

1. **CI/CD 集成**:
   - 在 GitHub Actions 中添加性能回归检测工作流
   - 设置性能基线并自动标记退化

2. **火焰图生成**:
   - 集成 `pprof` 生成 CPU 火焰图
   - 识别热点函数进行针对性优化

3. **WASM 专用测试**:
   ```bash
   # 在 wasm32-unknown-unknown 目标上运行测试
   cargo test --target wasm32-unknown-unknown --features std
   ```

### 6.4 相关测试文件

- `vendor_modules_test.rs`: 功能正确性测试 (72+ 测试用例)
- `vendor_modules_bench.rs`: Criterion 风格基准测试

---

## 7. 附录: 事件 ID 映射

根据 `src/lib.rs` 中的 `event_types` 模块，各模块对应的事件 ID 范围：

| 模块 | 事件 ID 范围 |
|-----|-------------|
| sig_flash_attention | 700-702 |
| sig_temporal_compress | 705-707 |
| sig_coherence_gate | 710-712 |
| sig_sparse_recovery | 715-717 |
| sig_mincut_person_match | 720-722 |
| sig_optimal_transport | 725-727 |
| lrn_dtw_gesture_learn | 730-733 |
| lrn_anomaly_attractor | 735-738 |
| lrn_meta_adapt | 740-743 |
| lrn_ewc_lifelong | 745-748 |
| spt_pagerank_influence | 760-762 |
| spt_micro_hnsw | 765-768 |
| spt_spiking_tracker | 770-773 |
| tmp_pattern_sequence | 790-793 |
| tmp_temporal_logic_guard | 795-797 |
| tmp_goap_autonomy | 800-803 |
| ais_prompt_shield | 820-823 |
| ais_behavioral_profiler | 825-828 |
| qnt_quantum_coherence | 850-852 |
| qnt_interference_search | 855-857 |
| aut_psycho_symbolic | 880-883 |
| aut_self_healing_mesh | 885-888 |
| exo_time_crystal | 680-682 |
| exo_hyperbolic_space | 685-687 |
