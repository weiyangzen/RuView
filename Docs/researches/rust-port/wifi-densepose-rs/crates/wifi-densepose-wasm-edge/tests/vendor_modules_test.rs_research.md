# vendor_modules_test.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
`vendor_modules_test.rs` 是 WiFi-DensePose WASM Edge 模块的综合集成测试套件，属于 ADR-041 架构中的 Category 7（测试与验证）。该文件为全部 24 个 WASM 供应商模块提供功能正确性验证，每个模块至少 3 个测试用例，总计 72+ 测试用例，外加跨模块集成测试。

### 1.2 核心职责
- **功能正确性验证**：验证每个模块的核心算法逻辑
- **状态机验证**：测试模块生命周期和状态转换
- **边界条件测试**：验证异常输入和边界情况处理
- **事件系统验证**：验证事件生成和传递
- **跨模块集成**：验证模块间的协同工作

### 1.3 测试设计原则

```rust
//! ADR-041 Category 7: Tests cover initialization, basic operation, and edge cases
//! for each module. At least 3 tests per module = 72+ tests total.
```

| 测试类型 | 数量 | 目的 |
|----------|------|------|
| 初始化测试 | 24 | 验证默认状态和构造函数 |
| 基础操作测试 | 24+ | 验证正常功能路径 |
| 边界条件测试 | 24+ | 验证异常输入处理 |
| 跨模块集成测试 | 3 | 验证模块间协作 |

---

## 2. 功能点目的

### 2.1 测试数据生成器

```rust
/// 生成相干相位（所有子载波对齐）
fn coherent_phases(n: usize, value: f32) -> Vec<f32> {
    vec![value; n]
}

/// 生成非相干相位（跨范围分布）
fn incoherent_phases(n: usize) -> Vec<f32> {
    (0..n)
        .map(|i| -3.14159 + (i as f32) * (6.28318 / n as f32))
        .collect()
}

/// 生成正弦波幅度
fn sine_amplitudes(n: usize, amplitude: f32, period: usize) -> Vec<f32> {
    (0..n)
        .map(|i| {
            let t = (i as f32) * 2.0 * 3.14159 / (period as f32);
            amplitude * (1.0 + libm::sinf(t)) * 0.5 + 0.1
        })
        .collect()
}

/// 生成均匀幅度
fn uniform_amplitudes(n: usize, value: f32) -> Vec<f32> {
    vec![value; n]
}

/// 生成斜坡幅度
fn ramp_amplitudes(n: usize, start: f32, end: f32) -> Vec<f32> {
    (0..n)
        .map(|i| start + (end - start) * (i as f32) / (n as f32 - 1.0))
        .collect()
}

/// 生成多人跟踪的方差模式
fn person_variance_pattern(n: usize, pattern_id: usize) -> Vec<f32> {
    (0..n)
        .map(|i| {
            let base = (pattern_id as f32 + 1.0) * 0.3;
            base + 0.1 * libm::sinf(i as f32 * (pattern_id as f32 + 1.0) * 0.5)
        })
        .collect()
}

/// 生成正常的 FrameInput
fn normal_frame_input() -> FrameInput {
    FrameInput {
        presence: 1, n_persons: 1, motion_energy: 0.05, coherence: 0.8,
        breathing_bpm: 16.0, heartrate_bpm: 72.0, fall_alert: false,
        intrusion_alert: false, person_id_active: true, vital_signs_active: true,
        seizure_detected: false, normal_gait: true,
    }
}
```

### 2.2 模块测试覆盖矩阵

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 模块类别          │ 模块名                    │ 测试函数                    │
├─────────────────────────────────────────────────────────────────────────────┤
│ Signal Intelligence│ sig_coherence_gate       │ init, accepts_coherent,     │
│                   │                           │ coherence_drops_with_noisy  │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ sig_flash_attention      │ init, produces_weights,     │
│                   │                           │ focused_activity            │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ sig_temporal_compress    │ init, stores_frames,        │
│                   │                           │ compression_ratio           │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ sig_sparse_recovery      │ init, no_dropout_passthru,  │
│                   │                           │ handles_dropout             │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ sig_mincut_person_match  │ init, tracks_one_person,    │
│                   │                           │ too_few_subcarriers         │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ sig_optimal_transport    │ init, identical_zero_dist,  │
│                   │                           │ distance_increases          │
├─────────────────────────────────────────────────────────────────────────────┤
│ Adaptive Learning │ lrn_dtw_gesture_learn    │ init, stillness_detection,  │
│                   │                           │ processes_motion            │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ lrn_anomaly_attractor    │ init, learns_stable_room,   │
│                   │                           │ detects_departure           │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ lrn_meta_adapt           │ init, default_params,       │
│                   │                           │ optimization_cycle          │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ lrn_ewc_lifelong         │ init, learns_and_predicts,  │
│                   │                           │ penalty_zero_without_prior  │
├─────────────────────────────────────────────────────────────────────────────┤
│ Spatial Reasoning │ spt_pagerank_influence   │ init, single_person,        │
│                   │                           │ multi_person                │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ spt_micro_hnsw           │ init, insert_and_search,    │
│                   │                           │ process_frame_emits_events  │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ spt_spiking_tracker      │ init, activates_zone,       │
│                   │                           │ no_activity_no_track        │
├─────────────────────────────────────────────────────────────────────────────┤
│ Temporal Analysis │ tmp_pattern_sequence     │ init, records_events,       │
│                   │                           │ on_timer                    │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ tmp_temporal_logic_guard │ init, normal_all_satisfied, │
│                   │                           │ detects_violation           │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ tmp_goap_autonomy        │ init, world_state_update,   │
│                   │                           │ plans_and_executes          │
├─────────────────────────────────────────────────────────────────────────────┤
│ AI Security       │ ais_prompt_shield        │ init, calibrates,           │
│                   │                           │ detects_replay              │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ ais_behavioral_profiler  │ init, matures,              │
│                   │                           │ detects_anomaly             │
├─────────────────────────────────────────────────────────────────────────────┤
│ Quantum-Inspired  │ qnt_quantum_coherence    │ init, uniform_high_coh,     │
│                   │                           │ spread_low_coh              │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ qnt_interference_search  │ init_uniform,               │
│                   │                           │ empty_room_converges,       │
│                   │                           │ normalization_preserved     │
├─────────────────────────────────────────────────────────────────────────────┤
│ Autonomous Systems│ aut_psycho_symbolic      │ init, empty_room,           │
│                   │                           │ fires_rules                 │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ aut_self_healing_mesh    │ init, healthy_nodes,        │
│                   │                           │ detects_degradation         │
├─────────────────────────────────────────────────────────────────────────────┤
│ Exotic/Research   │ exo_time_crystal         │ init, constant_no_detect,   │
│                   │                           │ periodic_autocorr           │
│                   ├───────────────────────────┼─────────────────────────────┤
│                   │ exo_hyperbolic_space     │ init, emits_three_events,   │
│                   │                           │ label_in_range              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 测试结构模板

每个模块遵循统一的 3 测试模式：

```rust
// ============================================================================
// N. 类别 -- 模块名 (3 tests)
// ============================================================================

#[test]
fn module_name_init() {
    // 验证初始状态
    let instance = Module::new();
    assert_eq!(instance.frame_count(), 0);
    assert!(!instance.is_initialized());  // 如适用
}

#[test]
fn module_name_basic_operation() {
    // 验证正常功能路径
    let mut instance = Module::new();
    // 处理若干帧...
    // 验证预期状态变化
}

#[test]
fn module_name_edge_case() {
    // 验证边界条件处理
    let mut instance = Module::new();
    // 测试异常输入、空输入、极端值等
}
```

### 3.2 典型测试实现示例

#### sig_coherence_gate 测试

```rust
#[test]
fn sig_coherence_gate_init() {
    let gate = CoherenceGate::new();
    assert_eq!(gate.frame_count(), 0);
    assert_eq!(gate.gate(), GateDecision::Accept);
}

#[test]
fn sig_coherence_gate_accepts_coherent_signal() {
    let mut gate = CoherenceGate::new();
    let phases = coherent_phases(16, 0.5);
    for _ in 0..50 {
        gate.process_frame(&phases);
    }
    assert_eq!(gate.gate(), GateDecision::Accept);
    assert!(gate.coherence() > 0.7);
}

#[test]
fn sig_coherence_gate_coherence_drops_with_noisy_deltas() {
    let mut gate = CoherenceGate::new();
    // 先建立相干性基线
    let phases = coherent_phases(16, 0.5);
    for _ in 0..30 {
        gate.process_frame(&phases);
    }
    let coh_before = gate.coherence();
    
    // 然后注入噪声
    let phases_a: Vec<f32> = (0..16).map(|i| (i as f32) * 0.3).collect();
    let phases_b: Vec<f32> = (0..16).map(|i| (i as f32) * -0.5 + 1.0).collect();
    for frame in 0..100 {
        if frame % 2 == 0 {
            gate.process_frame(&phases_a);
        } else {
            gate.process_frame(&phases_b);
        }
    }
    let coh_after = gate.coherence();
    assert!(coh_after < coh_before);
}
```

#### lrn_anomaly_attractor 测试

```rust
#[test]
fn lrn_anomaly_attractor_learns_stable_room() {
    let mut det = AttractorDetector::new();
    // 使用微小扰动进行 Lyapunov 计算
    // （常量数据会产生零增量，导致 lyapunov_count 保持为 0）
    for i in 0..220 {
        let tiny = (i as f32) * 1e-5;
        let phases = [0.1 + tiny; 8];
        let amps = [1.0 + tiny; 8];
        det.process_frame(&phases, &amps, tiny);
    }
    assert!(det.is_initialized());
    let at = det.attractor_type();
    assert!(at != AttractorType::Unknown);
}

#[test]
fn lrn_anomaly_attractor_detects_departure() {
    let mut det = AttractorDetector::new();
    // 学习阶段（同上）
    for i in 0..220 {
        let tiny = (i as f32) * 1e-5;
        let phases = [0.1 + tiny; 8];
        let amps = [1.0 + tiny; 8];
        det.process_frame(&phases, &amps, tiny);
    }
    assert!(det.is_initialized());
    
    // 注入大幅偏离
    let wild_phases = [5.0f32; 8];
    let wild_amps = [50.0f32; 8];
    let events = det.process_frame(&wild_phases, &wild_amps, 10.0);
    let has_departure = events.iter().any(|&(id, _)| id == EVENT_BASIN_DEPARTURE);
    assert!(has_departure);
}
```

### 3.3 跨模块集成测试

```rust
// ============================================================================
// Cross-module integration tests (bonus)
// ============================================================================

#[test]
fn cross_module_coherence_gate_feeds_attractor() {
    let mut gate = CoherenceGate::new();
    let mut attractor = AttractorDetector::new();

    // 使用微小扰动使吸引子的 Lyapunov 计数累积
    for i in 0..220 {
        let tiny = (i as f32) * 1e-5;
        let phases: Vec<f32> = (0..16).map(|_| 0.3 + tiny).collect();
        let amps: Vec<f32> = (0..8).map(|_| 1.0 + tiny).collect();
        gate.process_frame(&phases);
        let coh = gate.coherence();
        attractor.process_frame(&phases[..8], &amps, coh);
    }
    assert!(attractor.is_initialized());
}

#[test]
fn cross_module_shield_and_coherence() {
    let mut shield = PromptShield::new();
    let mut qc = QuantumCoherenceMonitor::new();

    for i in 0..100u32 {
        let phases = coherent_phases(16, (i as f32) * 0.01);
        let amps = uniform_amplitudes(16, 1.0);
        shield.process_frame(&phases, &amps);
        qc.process_frame(&phases);
    }
    assert!(shield.is_calibrated());
    assert_eq!(qc.frame_count(), 100);
}

#[test]
fn cross_module_all_modules_construct() {
    // 验证所有 24 个模块可成功构造
    let _cg = CoherenceGate::new();
    let _fa = FlashAttention::new();
    // ... 其他 22 个模块
    assert!(true, "all 24 vendor modules constructed successfully");
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
vendor_modules_test.rs (1180 lines)
├── Imports (行 1-69)
│   ├── 信号智能模块
│   ├── 自适应学习模块
│   ├── 空间推理模块
│   ├── 时序分析模块
│   ├── AI 安全模块
│   ├── 量子启发模块
│   ├── 自主系统模块
│   └── 奇异研究模块
├── Test Data Generators (行 71-134)
│   ├── coherent_phases
│   ├── incoherent_phases
│   ├── sine_amplitudes
│   ├── uniform_amplitudes
│   ├── ramp_amplitudes
│   ├── person_variance_pattern
│   └── normal_frame_input
├── Module Tests (行 136-1114)
│   ├── 1-6: Signal Intelligence
│   ├── 7-10: Adaptive Learning
│   ├── 11-13: Spatial Reasoning
│   ├── 14-16: Temporal Analysis
│   ├── 17-18: AI Security
│   ├── 19-20: Quantum-Inspired
│   ├── 21-22: Autonomous Systems
│   └── 23-24: Exotic/Research
└── Cross-module Tests (行 1116-1179)
```

### 4.2 关键代码路径

| 路径 | 行号 | 功能描述 |
|------|------|----------|
| Test Data Generators | 71-134 | 合成测试数据生成 |
| sig_coherence_gate_init | 140-145 | 门控初始化测试 |
| lrn_anomaly_attractor_learns_stable_room | 447-461 | 吸引子学习测试 |
| spt_micro_hnsw_insert_and_search | 609-626 | HNSW 搜索测试 |
| tmp_temporal_logic_guard_detects_violation | 746-756 | LTL 违规检测 |
| cross_module_coherence_gate_feeds_attractor | 1120-1135 | 跨模块集成 |

### 4.3 被测模块源文件映射

| 模块前缀 | 数量 | 源文件路径 |
|----------|------|------------|
| `sig_*` | 6 | `src/sig_*.rs` |
| `lrn_*` | 4 | `src/lrn_*.rs` |
| `spt_*` | 3 | `src/spt_*.rs` |
| `tmp_*` | 3 | `src/tmp_*.rs` |
| `ais_*` | 2 | `src/ais_*.rs` |
| `qnt_*` | 2 | `src/qnt_*.rs` |
| `aut_*` | 2 | `src/aut_*.rs` |
| `exo_*` | 2 | `src/exo_*.rs` |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```toml
[dependencies]
libm = "0.2"  # no_std 数学库 (sinf, cosf, sqrtf, fabsf)
```

### 5.2 事件常量导入

```rust
// 从各模块导入事件 ID 用于测试验证
use wifi_densepose_wasm_edge::sig_sparse_recovery::{
    SparseRecovery, EVENT_RECOVERY_COMPLETE, EVENT_DROPOUT_RATE,
};
use wifi_densepose_wasm_edge::lrn_anomaly_attractor::{
    AttractorDetector, AttractorType, EVENT_BASIN_DEPARTURE,
};
use wifi_densepose_wasm_edge::spt_micro_hnsw::{
    MicroHnsw, EVENT_NEAREST_MATCH_ID,
};
// ... 其他事件导入
```

### 5.3 编译配置

```bash
# 标准测试运行
cd rust-port/wifi-densepose-rs
cargo test -p wifi-densepose-wasm-edge --features std -- --nocapture

# 特定模块测试
cargo test -p wifi-densepose-wasm-edge --features std sig_coherence_gate -- --nocapture

# 仅跨模块集成测试
cargo test -p wifi-densepose-wasm-edge --features std cross_module -- --nocapture
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 描述 | 影响 |
|------|----------|------|------|
| **测试数据单一** | 中 | 主要使用合成数据，缺乏真实 CSI 特征 | 可能遗漏真实场景 bug |
| **状态依赖测试** | 中 | 部分测试依赖前置状态（如学习阶段） | 测试顺序敏感 |
| **硬编码阈值** | 低 | 测试断言使用固定阈值 | 硬件差异导致 flaky |
| **覆盖率缺口** | 中 | 每个模块仅 3 个基础测试 | 复杂分支未覆盖 |

### 6.2 边界条件处理

```rust
// 1. 最小输入检查
#[test]
fn sig_mincut_person_match_too_few_subcarriers() {
    let mut pm = PersonMatcher::new();
    let amps = [1.0f32; 4];
    let vars = [0.5f32; 4];
    let events = pm.process_frame(&amps, &vars, 1);
    assert!(events.is_empty(), "too few subcarriers should return empty");
}

// 2. 空输入处理
#[test]
fn test_first_frame_no_events() {
    let mut g = CoherenceGate::new();
    assert!(g.process_frame(&[0.0; 16]).is_empty());
}

// 3. 极端值处理
#[test]
fn lrn_anomaly_attractor_detects_departure() {
    // 注入极端值: wild_phases = [5.0f32; 8], wild_amps = [50.0f32; 8]
}
```

### 6.3 改进建议

#### 短期（1-2 周）

1. **参数化测试**
   ```rust
   #[test_case(16, 0.5)]
   #[test_case(32, 0.3)]
   #[test_case(64, 0.7)]
   fn sig_coherence_gate_with_params(n_sc: usize, phase_val: f32) {
       // 测试不同子载波数
   }
   ```

2. **属性测试（Property Testing）**
   ```rust
   use proptest::prelude::*;
   
   proptest! {
       #[test]
       fn coherence_always_in_range(phases in vec(-3.14f32..3.14, 16)) {
           let mut gate = CoherenceGate::new();
           gate.process_frame(&phases);
           let coh = gate.coherence();
           prop_assert!(coh >= 0.0 && coh <= 1.0);
       }
   }
   ```

3. **真实数据回放**
   ```rust
   #[test]
   fn with_recorded_csi_data() {
       let csi_frames = load_csi_recording("test_data/office_walk.csi");
       // 使用真实录制的 CSI 数据测试
   }
   ```

#### 中期（1-2 月）

4. **模糊测试**
   ```rust
   use libfuzzer_sys::fuzz_target;
   
   fuzz_target!(|data: &[u8]| {
       if let Ok(phases) = parse_phases(data) {
           let mut gate = CoherenceGate::new();
           gate.process_frame(&phases);
           // 不应 panic
       }
   });
   ```

5. **并发测试**
   ```rust
   #[test]
   fn concurrent_module_access() {
       use std::sync::Arc;
       use std::thread;
       
       let module = Arc::new(Mutex::new(CoherenceGate::new()));
       // 多线程并发访问测试
   }
   ```

6. **内存安全测试**
   ```rust
   #[test]
   fn no_heap_allocation() {
       // 验证模块处理过程中无堆分配
   }
   ```

#### 长期（3-6 月）

7. **自动化测试生成**
   ```rust
   // 基于模块接口自动生成边界测试
   #[test_generator]
   fn generate_boundary_tests(module: &dyn VendorModule) -> Vec<TestCase> {
       // 自动生成边界值测试
   }
   ```

8. **硬件在环测试**
   ```rust
   #[cfg(feature = "esp32-hil")]
   mod hil_tests {
       // 在真实 ESP32-S3 上运行测试
   }
   ```

### 6.4 测试覆盖率缺口分析

| 模块 | 当前测试 | 缺失场景 | 优先级 |
|------|----------|----------|--------|
| sig_sparse_recovery | 基础 dropout | 极端 50%+ dropout | 高 |
| lrn_dtw_gesture_learn | 单模板 | 16 模板满载 | 中 |
| spt_micro_hnsw | 64 向量 | 并发插入/查询 | 中 |
| aut_self_healing_mesh | 4 节点 | 16 节点扩展 | 低 |
| qnt_interference_search | 均匀分布 | 偏态分布收敛 | 中 |

---

## 7. 附录

### 7.1 测试运行示例

```
running 75 tests
test sig_coherence_gate_init ... ok
test sig_coherence_gate_accepts_coherent_signal ... ok
test sig_coherence_gate_coherence_drops_with_noisy_deltas ... ok
test sig_flash_attention_init ... ok
test sig_flash_attention_produces_weights ... ok
test sig_flash_attention_focused_activity ... ok
...
test cross_module_coherence_gate_feeds_attractor ... ok
test cross_module_shield_and_coherence ... ok
test cross_module_all_modules_construct ... ok

test result: ok. 75 passed; 0 failed; 0 ignored
```

### 7.2 事件 ID 速查表

| 模块 | 事件 | ID | 测试验证 |
|------|------|-----|----------|
| sig_sparse_recovery | RECOVERY_COMPLETE | 715 | ✅ |
| sig_sparse_recovery | DROPOUT_RATE | 717 | ✅ |
| lrn_anomaly_attractor | BASIN_DEPARTURE | 737 | ✅ |
| spt_micro_hnsw | NEAREST_MATCH_ID | 765 | ✅ |
| spt_spiking_tracker | SPIKE_RATE | 772 | ✅ |
| ais_prompt_shield | REPLAY_ATTACK | 820 | ✅ |
| ais_behavioral_profiler | BEHAVIOR_ANOMALY | 825 | ✅ |
| aut_psycho_symbolic | INFERENCE_RESULT | 880 | ✅ |
| aut_self_healing_mesh | NODE_DEGRADED | 885 | ✅ |
| exo_time_crystal | CRYSTAL_DETECTED | 680 | ✅ |

### 7.3 相关文档

- ADR-041: Vendor Module Architecture
- ADR-040: WASM Edge Architecture
- Rust Testing Guide: https://doc.rust-lang.org/book/ch11-00-testing.html
- Property Testing in Rust: https://altsysrq.github.io/proptest-book/
