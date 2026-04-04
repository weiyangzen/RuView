# coherence.rs 深度研究文档

## 场景与职责

`coherence.rs` 实现了 **相位相干门控（Phase Coherence Gating）** 机制，用于判断无线环境是否足够稳定以进行模型更新。这是 ADR-031 架构中的关键稳定性保障组件。

### 核心职责

1. **环境稳定性检测**：通过分析相位差的一致性判断多径环境是否稳定
2. **模型更新门控**：仅在环境稳定时允许模型更新，避免瞬态干扰影响
3. **滞后控制（Hysteresis）**：防止门控在阈值边界频繁切换

### 典型应用场景

- **门打开/关闭**：多径环境突变，相位相干性下降
- **人员进入/离开**：信号反射路径变化
- **静态环境**：相位稳定，相干性高，允许融合

### 在系统中的位置

- **所属 crate**: `wifi-densepose-ruvector`
- **所属模块**: `viewpoint`
- **调用方**: `fusion.rs` 中的 `MultistaticArray`
- **相关组件**: `crv/mod.rs` 中的 `CoherenceGateState`（语义映射层）

---

## 功能点目的

### 1. 相干度计算

**核心公式**：
```text
coherence = |mean(exp(j * delta_phi))|
          = sqrt((mean(cos(delta_phi)))^2 + (mean(sin(delta_phi)))^2)
```

**物理意义**：
- 将相位差转换为复平面上的单位相量（unit phasor）
- 相量均值的模长反映相位一致性
- 值域 `[0, 1]`：1.0 表示完全相干，0.0 表示完全随机

### 2. 相干门控（CoherenceGate）

**状态机设计**：
```
Closed (拒绝更新)
   │ coherence >= threshold
   ▼
Open (允许更新)
   │ coherence < threshold - hysteresis
   ▼
Closed
```

**目的**：
- 避免在环境瞬变期间进行模型更新
- 滞后带防止门控抖动

### 3. 滚动窗口状态（CoherenceState）

**功能**：
- 维护固定大小的循环缓冲区存储相位差
- 增量更新相干度估计（O(1) 更新复杂度）
- 支持热启动（warm-up）阶段

---

## 具体技术实现

### 关键数据结构

```rust
/// 滚动相干状态
pub struct CoherenceState {
    phase_diffs: Vec<f32>,  // 循环缓冲区：相位差（弧度）
    write_pos: usize,       // 写入位置
    count: usize,           // 有效条目数（<= capacity）
    sum_cos: f64,           // cos(phase_diff) 累加和
    sum_sin: f64,           // sin(phase_diff) 累加和
}

/// 相干门控（带滞后）
pub struct CoherenceGate {
    pub threshold: f32,     // 开门阈值（通常 0.7）
    pub hysteresis: f32,    // 滞后带（通常 0.05）
    gate_open: bool,        // 当前门状态
    total_evaluations: u64, // 总评估次数
    open_count: u64,        // 开门次数
}
```

### 关键流程

#### 1. 滚动窗口更新 (`CoherenceState::push`)

```rust
pub fn push(&mut self, phase_diff: f32)
```

**算法**：
1. 缓冲区满时：驱逐最旧条目，从累加和中减去其贡献
2. 写入新条目，更新累加和
3. 移动写指针（循环）

**复杂度**：O(1) 时间，O(window_size) 空间

#### 2. 相干度计算 (`CoherenceState::coherence`)

```rust
pub fn coherence(&self) -> f32
```

**计算**：
```rust
mean_cos = sum_cos / count
mean_sin = sum_sin / count
coherence = sqrt(mean_cos^2 + mean_sin^2)
```

#### 3. 门控评估 (`CoherenceGate::evaluate`)

```rust
pub fn evaluate(&mut self, coherence: f32) -> bool
```

**状态转换逻辑**：
```rust
if gate_open {
    // 当前开门：相干性低于 (threshold - hysteresis) 才关门
    if coherence < self.threshold - self.hysteresis {
        self.gate_open = false;
    }
} else {
    // 当前关门：相干性超过 threshold 才开门
    if coherence >= self.threshold {
        self.gate_open = true;
    }
}
```

#### 4. 无状态门控函数 (`coherence_gate`)

```rust
pub fn coherence_gate(phase_diffs: &[f32], threshold: f32) -> bool
```

**用途**：快速单次评估，无需维护状态

### 默认参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `threshold` | 0.7 | 开门阈值 |
| `hysteresis` | 0.05 | 滞后带宽度 |
| `window_size` | 50 | 滚动窗口大小（帧数） |

---

## 关键代码路径与文件引用

### 核心实现位置

| 结构/方法 | 代码位置 |
|-----------|----------|
| `CoherenceState` | 行 27-120 |
| `CoherenceState::push` | 行 65-83 |
| `CoherenceState::coherence` | 行 88-96 |
| `CoherenceGate` | 行 131-213 |
| `CoherenceGate::evaluate` | 行 172-192 |
| `coherence_gate` (无状态) | 行 228-240 |
| `compute_coherence` | 行 245-256 |

### 测试覆盖

**测试模块位置**：行 262-383

**关键测试用例**：
- `coherent_phase_returns_high_value`：验证相干相位产生高相干值
- `random_phase_returns_low_value`：验证随机相位产生低相干值
- `gate_hysteresis_prevents_toggling`：验证滞后防止抖动
- `coherence_state_rolling_window`：验证滚动窗口行为
- `gate_duty_cycle_tracks_correctly`：验证占空比统计

### 调用链

```
MultistaticArray::fuse (fusion.rs)
  ├── coherence_state.coherence()
  └── coherence_gate.evaluate(coherence)
        └── 决定是否允许融合继续
```

---

## 依赖与外部交互

### 内部依赖

| 依赖项 | 类型 | 说明 |
|--------|------|------|
| `fusion.rs` | 调用方 | `MultistaticArray` 使用相干门控 |
| `mod.rs` | 模块导出 | 公开 `CoherenceGate`, `CoherenceState` |
| `crv/mod.rs` | 语义映射 | `CoherenceGateState` 将门控状态映射到 CRV AOL 语义 |

### CRV 集成

`crv/mod.rs` 中的 `CoherenceGateState` 枚举将相干门控状态映射到 CRV（Coordinate Remote Viewing）协议的 AOL（Analytical Overlay）检测语义：

```rust
pub enum CoherenceGateState {
    Accept,       // 干净信号线
    PredictOnly,  // 轻度 AOL
    Reject,       // 强 AOL（纯噪声）
    Recalibrate,  // 环境变化检测
}
```

### 与 wasm-edge 的区分

**注意**：存在两个独立的相干门控实现：

| 组件 | 位置 | 用途 | 复杂度 |
|------|------|------|--------|
| `coherence.rs` | `wifi-densepose-ruvector` | 高级融合门控 | 滚动窗口 + 滞后 |
| `sig_coherence_gate.rs` | `wifi-densepose-wasm-edge` | 底层 CSI 帧过滤 | Z-score + Welford |

两者设计目标不同：
- `coherence.rs`：基于相位差的相干性评估
- `sig_coherence_gate.rs`：基于子载波相量的实时帧级过滤

---

## 风险、边界与改进建议

### 已知风险

1. **窗口大小选择困境**
   - 过大：响应环境变化慢
   - 过小：对噪声敏感
   - 默认 50 帧可能不适合所有场景

2. **f64/f32 混合精度**
   - `sum_cos`/`sum_sin` 使用 f64 累加
   - 但输出转为 f32，可能损失精度

3. **滞后参数调优困难**
   - `threshold` 和 `hysteresis` 高度依赖具体环境
   - 缺乏自适应调整机制

### 边界条件

| 边界情况 | 处理方式 |
|----------|----------|
| 空相位差列表 | `coherence_gate` 返回 false；`compute_coherence` 返回 0.0 |
| 单一样本 | 相干值为 1.0（cos² + sin² = 1） |
| 缓冲区未满 | 使用实际计数而非容量计算均值 |
| 阈值/滞后越界 | `clamp(0.0, 1.0)` 和 `clamp(0.0, threshold)` 保护 |

### 改进建议

1. **自适应阈值**
   ```rust
   // 建议：根据历史相干性分布动态调整阈值
   // 例如：threshold = mean(coherence) - 2 * std(coherence)
   ```

2. **多时间尺度分析**
   ```rust
   // 建议：维护多个时间尺度的相干状态
   // 短窗口：快速检测瞬变
   // 长窗口：评估长期稳定性
   ```

3. **与 sig_coherence_gate 的统一**
   ```rust
   // 建议：考虑将两个门控机制整合
   // 底层 CSI 门控 -> 快速过滤
   // 高层融合门控 -> 质量评估
   // 统一接口和事件系统
   ```

4. **增强诊断信息**
   ```rust
   // 建议：添加相干性趋势分析
   // - 上升/下降速率
   // - 周期性波动检测
   // - 与历史模式的相似度
   ```

5. **配置热更新**
   ```rust
   // 建议：支持运行时调整 threshold/hysteresis
   // 无需重建 MultistaticArray
   ```

### 测试覆盖建议

当前测试已覆盖主要功能，但可补充：
- 极端相位值测试（接近 ±PI）
- 长时间运行数值稳定性测试
- 多线程并发访问测试（如适用）
- 与真实 CSI 数据的一致性验证
