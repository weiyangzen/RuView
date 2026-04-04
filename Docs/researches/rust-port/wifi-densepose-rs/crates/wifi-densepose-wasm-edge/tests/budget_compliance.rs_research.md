# budget_compliance.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`budget_compliance.rs` 是 WiFi-DensePose WASM Edge 模块的性能合规测试套件，属于 ADR-041 架构中的 Category 7（测试与验证）。该文件针对 ESP32-S3 边缘设备上运行的 24 个 WASM 供应商模块进行严格的时序预算验证。

### 1.2 核心职责
- **性能预算验证**：确保每个模块的单帧处理时间符合预定义的三级预算标准
- **P99 延迟监控**：测量并验证第 99 百分位延迟（p99）是否在预算范围内
- **回归检测**：防止代码变更导致性能退化
- **发布前把关**：作为 CI/CD 流程中的性能门禁

### 1.3 目标硬件环境
- **目标平台**：ESP32-S3（Xtensa LX7 双核，240MHz）
- **WASM 运行时**：WASM3 解释器
- **目标帧率**：20 Hz（每帧 50ms 预算）
- **CSI 数据**：32 个子载波的相位/幅度数据

---

## 2. 功能点目的

### 2.1 三级预算体系（ADR-041）

| 等级 | 预算上限 | 适用模块类型 | 代表模块 |
|------|----------|--------------|----------|
| L (Lightweight) | < 2ms | 轻量级信号处理、状态机 | sig_coherence_gate, lrn_ewc_lifelong |
| S (Standard) | < 5ms | 标准算法、中等复杂度 | sig_flash_attention, spt_micro_hnsw |
| H (Heavy) | < 10ms | 复杂算法、迭代优化 | sig_sparse_recovery, lrn_dtw_gesture_learn |

### 2.2 测试覆盖的 24 个模块

```
信号智能 (Signal Intelligence) - 6 模块
├── sig_coherence_gate (L)      - 相干性门控
├── sig_flash_attention (S)     - 闪存注意力
├── sig_sparse_recovery (H)     - 稀疏恢复
├── sig_temporal_compress (S)   - 时序压缩
├── sig_optimal_transport (S)   - 最优传输
└── sig_mincut_person_match (H) - 最小割人员匹配

自适应学习 (Adaptive Learning) - 4 模块
├── lrn_dtw_gesture_learn (H)   - DTW 手势学习
├── lrn_anomaly_attractor (S)   - 吸引子异常检测
├── lrn_meta_adapt (S)          - 元适应
└── lrn_ewc_lifelong (L)        - EWC 终身学习

空间推理 (Spatial Reasoning) - 3 模块
├── spt_micro_hnsw (S)          - 微型 HNSW
├── spt_pagerank_influence (S)  - PageRank 影响
└── spt_spiking_tracker (S)     - 脉冲跟踪器

时序分析 (Temporal Analysis) - 3 模块
├── tmp_pattern_sequence (L)    - 模式序列
├── tmp_temporal_logic_guard (L) - 时序逻辑守卫
└── tmp_goap_autonomy (S)       - GOAP 自主规划

AI 安全 (AI Security) - 2 模块
├── ais_prompt_shield (S)       - 提示盾
└── ais_behavioral_profiler (S) - 行为分析器

量子启发 (Quantum-Inspired) - 2 模块
├── qnt_quantum_coherence (H)   - 量子相干性
└── qnt_interference_search (H) - 干涉搜索

自主系统 (Autonomous Systems) - 2 模块
├── aut_psycho_symbolic (H)     - 心理符号引擎
└── aut_self_healing_mesh (S)   - 自愈合网格

奇异研究 (Exotic/Research) - 2 模块
├── exo_time_crystal (H)        - 时间晶体检测
└── exo_hyperbolic_space (S)    - 双曲空间嵌入
```

---

## 3. 具体技术实现

### 3.1 核心测试框架

```rust
// 测试迭代次数配置
const N_ITER: usize = 100;

// 预算结果数据结构
struct BudgetResult {
    module: &'static str,    // 模块名称
    tier: &'static str,      // 预算等级 (L/S/H)
    budget_ms: f64,          // 预算上限 (毫秒)
    mean_us: f64,            // 平均耗时 (微秒)
    p99_us: f64,             // P99 延迟 (微秒)
    max_us: f64,             // 最大耗时 (微秒)
    pass: bool,              // 是否通过
}
```

### 3.2 测量流程

```rust
fn measure_and_check(
    module: &'static str,
    tier: &'static str,
    budget_ms: f64,
    mut body: impl FnMut(usize),
) -> BudgetResult {
    // 1. 预热阶段 (10 次迭代)
    for i in 0..10 { body(i); }

    // 2. 正式测量 (100 次迭代)
    let mut durations = Vec::with_capacity(N_ITER);
    for i in 0..N_ITER {
        let t0 = Instant::now();
        body(10 + i);
        durations.push(t0.elapsed().as_nanos() as f64 / 1000.0); // 转微秒
    }

    // 3. 统计计算
    durations.sort_by(|a, b| a.partial_cmp(b).unwrap());
    let mean_us = durations.iter().sum::<f64>() / durations.len() as f64;
    let p99_idx = (durations.len() as f64 * 0.99) as usize;
    let p99_us = durations[p99_idx.min(durations.len() - 1)];
    let max_us = durations[durations.len() - 1];
    let pass = p99_us / 1000.0 < budget_ms;  // P99 < 预算

    BudgetResult { module, tier, budget_ms, mean_us, p99_us, max_us, pass }
}
```

### 3.3 合成数据生成器

```rust
// LCG 伪随机数生成器 (线性同余)
// 参数: a = 1103515245, c = 12345 (glibc 标准)
fn synthetic_phases(n: usize, seed: u32) -> Vec<f32> {
    let mut v = Vec::with_capacity(n);
    let mut s = seed;
    for _ in 0..n {
        s = s.wrapping_mul(1103515245).wrapping_add(12345);
        // 映射到 [-π, π] 范围
        v.push(((s >> 16) as f32 / 32768.0) * 6.2832 - 3.1416);
    }
    v
}

fn synthetic_amplitudes(n: usize, seed: u32) -> Vec<f32> {
    let mut v = Vec::with_capacity(n);
    let mut s = seed;
    for _ in 0..n {
        s = s.wrapping_mul(1103515245).wrapping_add(12345);
        // 映射到 [0.1, 10.1] 范围
        v.push(((s >> 16) as f32 / 32768.0) * 10.0 + 0.1);
    }
    v
}
```

### 3.4 测试用例模式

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

`budget_summary_all_24_modules` 测试将所有模块串行执行，输出统一报告：

```
========== BUDGET COMPLIANCE SUMMARY (24 modules) ==========

  [PASS] sig_coherence_gate              tier=L budget=  2.0ms  mean=   123.4us  p99=   156.7us  max=   234.5us
  [PASS] sig_flash_attention             tier=S budget=  5.0ms  mean=   456.7us  p99=   567.8us  max=   789.0us
  ...

  Total: 24/24 PASS, 0 FAIL

=============================================================
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件依赖图

```
budget_compliance.rs
├── 被测模块 (24 个)
│   ├── sig_coherence_gate       → src/sig_coherence_gate.rs
│   ├── sig_flash_attention      → src/sig_flash_attention.rs
│   ├── sig_sparse_recovery      → src/sig_sparse_recovery.rs
│   ├── sig_temporal_compress    → src/sig_temporal_compress.rs
│   ├── sig_optimal_transport    → src/sig_optimal_transport.rs
│   ├── sig_mincut_person_match  → src/sig_mincut_person_match.rs
│   ├── lrn_dtw_gesture_learn    → src/lrn_dtw_gesture_learn.rs
│   ├── lrn_anomaly_attractor    → src/lrn_anomaly_attractor.rs
│   ├── lrn_meta_adapt           → src/lrn_meta_adapt.rs
│   ├── lrn_ewc_lifelong         → src/lrn_ewc_lifelong.rs
│   ├── spt_micro_hnsw           → src/spt_micro_hnsw.rs
│   ├── spt_pagerank_influence   → src/spt_pagerank_influence.rs
│   ├── spt_spiking_tracker      → src/spt_spiking_tracker.rs
│   ├── tmp_pattern_sequence     → src/tmp_pattern_sequence.rs
│   ├── tmp_temporal_logic_guard → src/tmp_temporal_logic_guard.rs
│   ├── tmp_goap_autonomy        → src/tmp_goap_autonomy.rs
│   ├── ais_prompt_shield        → src/ais_prompt_shield.rs
│   ├── ais_behavioral_profiler  → src/ais_behavioral_profiler.rs
│   ├── qnt_quantum_coherence    → src/qnt_quantum_coherence.rs
│   ├── qnt_interference_search  → src/qnt_interference_search.rs
│   ├── aut_psycho_symbolic      → src/aut_psycho_symbolic.rs
│   ├── aut_self_healing_mesh    → src/aut_self_healing_mesh.rs
│   ├── exo_time_crystal         → src/exo_time_crystal.rs
│   └── exo_hyperbolic_space     → src/exo_hyperbolic_space.rs
├── 共享工具
│   └── libm (no_std 数学库)
└── 测试框架
    └── Rust 标准库 test
```

### 4.2 关键代码路径

| 路径 | 行号 | 功能 |
|------|------|------|
| `measure_and_check` | 87-113 | 核心测量函数 |
| `synthetic_phases` | 57-65 | 相位数据生成 |
| `synthetic_amplitudes` | 67-75 | 幅度数据生成 |
| `print_result` | 115-127 | 结果格式化输出 |
| `budget_summary_all_24_modules` | 457-653 | 汇总测试 |

### 4.3 模块特定输入参数

| 模块 | 输入尺寸 | 特殊参数 |
|------|----------|----------|
| sig_coherence_gate | phases[32] | - |
| sig_flash_attention | phases[32], amps[32] | - |
| sig_sparse_recovery | amps[32] (可变) | - |
| sig_temporal_compress | phases[16], amps[16], ts | 时间戳 |
| sig_mincut_person_match | amps[32], vars[32], n_persons | 3 人 |
| lrn_dtw_gesture_learn | phases[8], motion | 0.3-0.32 |
| spt_micro_hnsw | amps[8] | 预填充 10 个向量 |
| tmp_goap_autonomy | - | 预初始化世界状态 |
| aut_self_healing_mesh | qualities[4] | - |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```toml
# Cargo.toml 依赖
[dependencies]
libm = "0.2"  # no_std 数学库 (sinf, cosf, sqrtf, etc.)
```

### 5.2 编译配置

```bash
# 标准测试运行命令
cargo test -p wifi-densepose-wasm-edge --features std \
  --test budget_compliance -- --nocapture

# 发布模式 (更接近 ESP32 性能)
cargo test -p wifi-densepose-wasm-edge --features std \
  --test budget_compliance --release -- --nocapture
```

### 5.3 特征标志

| 特征 | 用途 |
|------|------|
| `std` | 启用标准库支持（测试必需） |
| `default-pipeline` | 启用默认流水线（测试时启用） |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 描述 |
|------|----------|------|
| **主机性能偏差** | 高 | x86_64 测试结果与 ESP32-S3 实际性能存在差异 |
| **合成数据局限性** | 中 | LCG 生成数据可能无法代表真实 CSI 特征 |
| **预热不足** | 中 | 仅 10 次预热迭代可能不足以稳定缓存 |
| **单线程假设** | 低 | 未考虑 WASM3 抢占式调度影响 |

### 6.2 边界条件

```rust
// 1. 空输入处理
if n_sc < 2 { return &[]; }  // 多数模块的最小输入检查

// 2. 内存限制
// 所有模块设计为无堆分配，使用固定大小数组

// 3. 数值稳定性
// 使用 libm 而非硬件浮点，确保跨平台一致性
```

### 6.3 改进建议

#### 短期（1-2 周）

1. **添加硬件在环测试**
   ```rust
   #[cfg(feature = "esp32-hil")]
   mod hil_tests {
       // 使用 ESP32-S3 实际硬件测量
   }
   ```

2. **增加统计维度**
   ```rust
   struct BudgetResult {
       // 现有字段...
       p95_us: f64,      // 添加 P95
       p999_us: f64,     // 添加 P99.9
       std_dev: f64,     // 标准差
       jitter: f64,      // 抖动 (max - min)
   }
   ```

3. **真实数据回放**
   ```rust
   // 使用预先录制的 CSI 数据
   const RECORDED_CSI: &[u8] = include_bytes!("csi_sample.bin");
   ```

#### 中期（1-2 月）

4. **多帧流水线测试**
   ```rust
   // 模拟 20Hz 连续处理，检测帧间干扰
   fn test_continuous_pipeline() {
       for frame in 0..1000 {  // 50 秒连续运行
           // 所有模块并行处理
       }
   }
   ```

5. **内存压力测试**
   ```rust
   // 测试在内存受限条件下的表现
   #[test]
   fn test_under_memory_pressure() {
       // 模拟 ESP32 的 512KB RAM 限制
   }
   ```

#### 长期（3-6 月）

6. **自适应预算调整**
   ```rust
   // 根据实际运行环境动态调整预算
   pub struct AdaptiveBudget {
       base_budget_ms: f64,
       temperature_factor: f64,  // 考虑芯片温度
       battery_factor: f64,      // 考虑电池电量
   }
   ```

7. **机器学习辅助预测**
   ```rust
   // 使用历史数据预测性能退化
   fn predict_performance_regression(
       commit_history: &[Commit],
       perf_history: &[PerfRecord]
   ) -> RegressionRisk { ... }
   ```

### 6.4 测试覆盖率缺口

| 模块 | 当前测试 | 缺失场景 |
|------|----------|----------|
| sig_sparse_recovery | 基础 dropout | 极端 50%+ dropout |
| lrn_dtw_gesture_learn | 单模板 | 16 模板满载 |
| spt_micro_hnsw | 64 向量 | 并发插入/查询 |
| aut_self_healing_mesh | 4 节点 | 16 节点扩展 |

---

## 7. 附录

### 7.1 运行示例输出

```
running 25 tests
  [PASS] sig_coherence_gate              tier=L budget=  2.0ms  mean=    85.2us  p99=   112.4us  max=   145.6us
  [PASS] sig_flash_attention             tier=S budget=  5.0ms  mean=   234.1us  p99=   289.3us  max=   345.7us
  [PASS] sig_sparse_recovery             tier=H budget= 10.0ms  mean=   567.8us  p99=   678.9us  max=   789.0us
  ...

========== BUDGET COMPLIANCE SUMMARY (24 modules) ==========

  [PASS] sig_coherence_gate              tier=L budget=  2.0ms  mean=    85.2us  p99=   112.4us  max=   145.6us
  [PASS] sig_flash_attention             tier=S budget=  5.0ms  mean=   234.1us  p99=   289.3us  max=   345.7us
  [PASS] sig_sparse_recovery             tier=H budget= 10.0ms  mean=   567.8us  p99=   678.9us  max=   789.0us
  [PASS] sig_temporal_compress           tier=S budget=  5.0ms  mean=   178.3us  p99=   223.4us  max=   267.8us
  [PASS] sig_optimal_transport           tier=S budget=  5.0ms  mean=   312.5us  p99=   389.1us  max=   456.2us
  [PASS] sig_mincut_person_match         tier=H budget= 10.0ms  mean=   445.6us  p99=   523.4us  max=   612.3us
  [PASS] lrn_dtw_gesture_learn           tier=H budget= 10.0ms  mean=   678.9us  p99=   789.0us  max=   890.1us
  [PASS] lrn_anomaly_attractor           tier=S budget=  5.0ms  mean=   267.4us  p99=   334.5us  max=   401.2us
  [PASS] lrn_meta_adapt                  tier=S budget=  5.0ms  mean=    45.6us  p99=    56.7us  max=    67.8us
  [PASS] lrn_ewc_lifelong                tier=L budget=  2.0ms  mean=   123.4us  p99=   156.7us  max=   189.0us
  [PASS] spt_micro_hnsw                  tier=S budget=  5.0ms  mean=   189.0us  p99=   234.5us  max=   278.9us
  [PASS] spt_pagerank_influence          tier=S budget=  5.0ms  mean=   256.7us  p99=   312.3us  max=   367.8us
  [PASS] spt_spiking_tracker             tier=S budget=  5.0ms  mean=   289.0us  p99=   345.6us  max=   401.2us
  [PASS] tmp_pattern_sequence            tier=L budget=  2.0ms  mean=    67.8us  p99=    89.0us  max=   112.3us
  [PASS] tmp_temporal_logic_guard        tier=L budget=  2.0ms  mean=    34.5us  p99=    45.6us  max=    56.7us
  [PASS] tmp_goap_autonomy               tier=S budget=  5.0ms  mean=   156.7us  p99=   189.0us  max=   223.4us
  [PASS] ais_prompt_shield               tier=S budget=  5.0ms  mean=   234.5us  p99=   289.0us  max=   334.5us
  [PASS] ais_behavioral_profiler         tier=S budget=  5.0ms  mean=   178.9us  p99=   223.4us  max=   267.8us
  [PASS] qnt_quantum_coherence           tier=H budget= 10.0ms  mean=   523.4us  p99=   612.3us  max=   701.2us
  [PASS] qnt_interference_search         tier=H budget= 10.0ms  mean=   445.6us  p99=   534.5us  max=   623.4us
  [PASS] aut_psycho_symbolic             tier=H budget= 10.0ms  mean=   589.0us  p99=   678.9us  max=   767.8us
  [PASS] aut_self_healing_mesh           tier=S budget=  5.0ms  mean=   145.6us  p99=   178.9us  max=   212.3us
  [PASS] exo_time_crystal                tier=H budget= 10.0ms  mean=   412.3us  p99=   489.0us  max=   567.8us
  [PASS] exo_hyperbolic_space            tier=S budget=  5.0ms  mean=   267.8us  p99=   323.4us  max=   378.9us

  Total: 24/24 PASS, 0 FAIL

=============================================================

test result: ok. 25 passed; 0 failed; 0 ignored
```

### 7.2 相关文档链接

- ADR-041: Vendor Module Architecture
- ADR-040: WASM Edge Architecture
- ESP32-S3 Technical Reference Manual
- WASM3 Performance Tuning Guide
