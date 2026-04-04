# coherence.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位
`coherence.rs` 是 ADR-040 旗舰模块之一，实现相位相干性监测，用于评估 WiFi CSI 信号质量和环境稳定性。

### 1.2 核心职责
- 计算子载波间的相位相干性（Phase Phasor Coherence）
- 检测多径干扰和环境变化
- 提供信号质量门控（Accept/Warn/Reject）
- 识别需要重新校准的场景

### 1.3 技术背景

**相位相干性**：衡量多个子载波相位变化的一致性。高相干性表示信号稳定、环境静态；低相干性表示多径干扰或环境变化剧烈。

**应用场景**：
- 手势检测前的信号质量检查
- 存在检测置信度加权
- 自动重新校准触发
- 异常检测（环境突变）

## 2. 功能点目的

### 2.1 相干性计算原理

**数学基础**：
- 计算相邻帧间相位差 `delta = phase[i] - prev_phase[i]`
- 将相位差转换为相量（phasor）：`e^(j*delta) = cos(delta) + j*sin(delta)`
- 计算平均相量的幅度作为相干性分数

```
相干性 = |mean(exp(j*delta))| ∈ [0, 1]
```

**解释**：
- 1.0：所有子载波相位变化相同（完美相干）
- 0.0：相位变化随机（完全不相干）

### 2.2 门控状态

```rust
pub enum GateState {
    Accept,  // 相干性 ≥ 0.7，信号质量良好
    Warn,    // 0.4 ≤ 相干性 < 0.7，预测可能降级
    Reject,  // 相干性 < 0.4，感应不可靠
}
```

**迟滞设计**：防止门控状态频繁切换

### 2.3 EMA 平滑

```rust
const ALPHA: f32 = 0.1;
self.smoothed_coherence = ALPHA * coherence + (1.0 - ALPHA) * self.smoothed_coherence;
```

- 平滑瞬时波动，提供稳定的质量指标

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct CoherenceMonitor {
    prev_phases: [f32; MAX_SC],      // 前一帧相位
    phasor_re: f32,                   // 平均相量实部
    phasor_im: f32,                   // 平均相量虚部
    smoothed_coherence: f32,          // EMA 平滑相干性
    frame_count: u32,                 // 帧计数
    gate: GateState,                  // 当前门控状态
    initialized: bool,                // 初始化标志
}
```

### 3.2 相干性计算算法

```rust
pub fn process_frame(&mut self, phases: &[f32]) -> f32 {
    let n_sc = phases.len().min(MAX_SC);
    
    // H-01 fix: 防止除零
    if n_sc == 0 {
        return self.smoothed_coherence;
    }
    
    if !self.initialized {
        // 第一帧：仅存储相位
        self.prev_phases[..n_sc].copy_from_slice(&phases[..n_sc]);
        self.initialized = true;
        return 1.0;
    }
    
    // 计算相位差的相量和
    let mut sum_re = 0.0f32;
    let mut sum_im = 0.0f32;
    
    for i in 0..n_sc {
        let delta = phases[i] - self.prev_phases[i];
        sum_re += cosf(delta);  // 实部 = cos(delta)
        sum_im += sinf(delta);  // 虚部 = sin(delta)
        self.prev_phases[i] = phases[i];
    }
    
    // 平均相量
    let n = n_sc as f32;
    let mean_re = sum_re / n;
    let mean_im = sum_im / n;
    
    // M-02 fix: 存储平均相量供 angle() 使用
    self.phasor_re = mean_re;
    self.phasor_im = mean_im;
    
    // 相干性 = 平均相量的幅度
    let coherence = sqrtf(mean_re * mean_re + mean_im * mean_im);
    
    // EMA 平滑
    self.smoothed_coherence = ALPHA * coherence + (1.0 - ALPHA) * self.smoothed_coherence;
    
    // 更新门控状态（带迟滞）
    self.update_gate();
    
    self.smoothed_coherence
}
```

### 3.3 迟滞门控逻辑

```rust
self.gate = match self.gate {
    GateState::Accept => {
        if self.smoothed_coherence < LOW_THRESHOLD {      // < 0.4
            GateState::Reject
        } else if self.smoothed_coherence < HIGH_THRESHOLD {  // < 0.7
            GateState::Warn
        } else {
            GateState::Accept
        }
    }
    GateState::Warn => {
        if self.smoothed_coherence >= HIGH_THRESHOLD {    // >= 0.7
            GateState::Accept
        } else if self.smoothed_coherence < LOW_THRESHOLD {   // < 0.4
            GateState::Reject
        } else {
            GateState::Warn
        }
    }
    GateState::Reject => {
        if self.smoothed_coherence >= HIGH_THRESHOLD {    // >= 0.7
            GateState::Accept
        } else {
            GateState::Reject
        }
    }
};
```

**迟滞特性**：
- Accept -> Reject：需跨越 0.4 和 0.7 两个阈值
- Reject -> Accept：需达到 0.7（不是 0.4）
- 防止在边界附近频繁切换

### 3.4 平均相量角度

```rust
pub fn mean_phasor_angle(&self) -> f32 {
    atan2f(self.phasor_im, self.phasor_re)
}
```

**用途**：指示主导相位漂移方向，可用于：
- 环境变化方向估计
- 多径成分分析

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── coherence.rs               # 本文件
├── lib.rs                     # 模块注册 (行41)
├── sig_coherence_gate.rs      # 相关：信号相干性门控
└── vendor_common.rs           # 本模块未使用
```

### 4.2 关键代码路径

**初始化**：
```
CoherenceMonitor::new() -> Self
  └─ 初始相干性 1.0（假设完美），状态 Accept
```

**主处理循环**：
```
process_frame(phases) -> f32
  ├─ 空输入检查 (H-01 fix)
  ├─ 初始化处理（第一帧）
  ├─ 计算相位差相量
  ├─ 计算平均相量和相干性
  ├─ EMA 平滑
  ├─ 更新门控状态
  └─ 返回平滑相干性
```

**查询接口**：
```
gate_state() -> GateState
coherence_score() -> f32
mean_phasor_angle() -> f32
```

### 4.3 在 lib.rs 中的集成

```rust
// lib.rs 行 585-606
struct CombinedState {
    coherence: coherence::CoherenceMonitor,
    // ...
}

// on_frame 中使用
let coh_score = state.coherence.process_frame(&phases[..max_sc]);
if state.frame_count % 20 == 0 {
    emit(event_types::COHERENCE_SCORE, coh_score);
}
```

### 4.4 测试覆盖

| 测试 | 目的 |
|------|------|
| `test_coherence_monitor_init` | 验证初始状态 |
| `test_empty_phases_returns_current_score` | 验证 H-01 fix |
| `test_first_frame_returns_one` | 验证初始化行为 |
| `test_constant_phases_high_coherence` | 验证高相干性检测 |
| `test_incoherent_phases_lower_coherence` | 验证低相干性检测 |
| `test_gate_hysteresis` | 验证迟滞行为 |
| `test_mean_phasor_angle_zero_for_no_drift` | 验证相量角度 |

## 5. 依赖与外部交互

### 5.1 外部依赖

**libm 函数**：
```rust
use libm::{cosf, sinf, sqrtf, atan2f};
```

**Host API**（通过 lib.rs 间接使用）：
- `csi_get_phase(subcarrier)` - 获取子载波相位

### 5.2 数据流

```
Host CSI 相位数据
    │
    v
CoherenceMonitor::process_frame()
    │
    ├─ 相干性分数 ──> lib.rs 事件输出
    ├─ 门控状态 ────> 其他模块质量判断
    └─ 相量角度 ────> 高级分析（可选）
```

### 5.3 模块关系

```
coherence.rs (基础相干性)
    │
    ├─ 被 lib.rs 直接使用（旗舰模块）
    ├─ 与 sig_coherence_gate.rs 相关（信号处理变体）
    └─ 为 gesture.rs, intrusion.rs 等提供质量信号
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| R1: 单帧相干性突变 | 瞬时干扰可能导致误判 | EMA 平滑（alpha=0.1）已缓解 |
| R2: 阈值固定 | 0.4/0.7 可能不适合所有环境 | 考虑自适应阈值 |
| R3: 子载波数限制 | MAX_SC=32 可能不足 | 文档化限制 |

### 6.2 边界条件

```rust
// H-01 fix: 空输入处理
if n_sc == 0 {
    return self.smoothed_coherence;  // 返回当前值，不更新
}

// 第一帧特殊处理
if !self.initialized {
    // 存储相位，返回 1.0（假设完美）
    return 1.0;
}

// 除零保护（n_sc 已检查不为 0）
let n = n_sc as f32;
let mean_re = sum_re / n;
```

### 6.3 改进建议

**短期**：
1. **自适应阈值**：根据环境历史动态调整阈值
   ```rust
   pub fn adapt_thresholds(&mut self, history: &[f32]) {
       let mean = history.iter().sum::<f32>() / history.len() as f32;
       self.high_threshold = mean * 1.2;
       self.low_threshold = mean * 0.8;
   }
   ```

2. **子载波加权**：根据子载波质量给予不同权重
   ```rust
   // 基于 SNR 或历史稳定性加权
   let weight = self.subcarrier_quality[i];
   sum_re += weight * cosf(delta);
   ```

**中期**：
3. **频域分析**：区分不同频率成分的相干性
4. **时间序列模型**：使用 ARMA 或 LSTM 预测相干性趋势

**长期**：
5. **与 CSI 重建集成**：低相干性时触发稀疏恢复
6. **多天线相干性**：MIMO 系统的空间相干性分析

### 6.4 性能特征

| 指标 | 值 | 备注 |
|------|-----|------|
| 内存占用 | ~152 bytes | 32 × 4 bytes + 元数据 |
| 每帧计算 | O(n_sc) | 与子载波数线性 |
| 三角函数调用 | 2 × n_sc | cosf + sinf |
| 事件频率 | 1 Hz | 每 20 帧输出 |

### 6.5 与 sig_coherence_gate.rs 对比

| 特性 | coherence.rs | sig_coherence_gate.rs |
|------|--------------|----------------------|
| 定位 | 旗舰模块 | 信号智能模块 |
| 算法 | 相位相量 | 可能更复杂 |
| 事件 ID | 2 (COHERENCE_SCORE) | 710-712 |
| 用途 | 通用质量监测 | 信号处理专用 |

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/coherence.rs*
