# sig_coherence_gate.rs 深度研究文档

## 场景与职责

`sig_coherence_gate.rs` 是 WiFi-DensePose WASM Edge 模块中的信号智能（Signal Intelligence）组件，属于 ADR-041 架构下的信号处理模块。该模块负责实现**相干门控帧过滤**功能，通过分析 CSI（Channel State Information）子载波相位数据的相干性，对输入帧进行质量分级和门控决策。

### 核心应用场景

1. **CSI 帧质量评估**：在多径环境或干扰场景下，评估 CSI 数据的相干性质量
2. **动态门控决策**：根据相干性分数将帧分类为 Accept/PredictOnly/Reject/Recalibrate 四种状态
3. **自适应阈值管理**：使用 Welford 在线统计算法跟踪相干性分数的均值和方差
4. **滞后状态机**：防止状态频繁抖动，提供稳定的帧质量评估

### 部署环境

- **目标平台**：ESP32-S3 微控制器（WASM3 解释器）
- **编译目标**：`wasm32-unknown-unknown`
- **性能预算**：Lightweight（< 2ms 每帧）

---

## 功能点目的

### 1. 相干性评分（Coherence Score）

通过计算子载波间相位差的单位相量（unit phasor）均值幅度，评估 CSI 帧的相干性：

- **高相干性**：所有子载波相位变化一致，相量指向相近方向
- **低相干性**：子载波相位变化不一致，相量相互抵消

### 2. 门控状态机（Gate State Machine）

| 状态 | 数值 | 含义 |
|------|------|------|
| Accept | 2.0 | 高质量帧，可用于所有处理 |
| PredictOnly | 1.0 | 中等质量，仅用于预测/插值 |
| Reject | 0.0 | 低质量帧，应丢弃 |
| Recalibrate | -1.0 | 方差漂移过大，需要重新校准 |

### 3. 滞后机制（Hysteresis）

- **Accept → PredictOnly**：需要连续 5 帧低于 LOW_THRESHOLD（0.40）
- **Reject → Accept**：需要连续 10 帧高于 HIGH_THRESHOLD（0.75）
- **Recalibrate 触发**：运行方差超过初始方差的 4 倍

### 4. 事件输出

| 事件 ID | 名称 | 触发条件 |
|---------|------|----------|
| 710 | GATE_DECISION | 每帧门控决策变化时 |
| 711 | COHERENCE_SCORE | 每帧计算相干性分数时 |
| 712 | RECALIBRATE_NEEDED | 检测到方差漂移时 |

---

## 具体技术实现

### 关键数据结构

```rust
/// 门控决策枚举
pub enum GateDecision {
    Accept,
    PredictOnly,
    Reject,
    Recalibrate,
}

/// Welford 在线统计累加器
struct WelfordStats {
    count: u32,   // 样本计数
    mean: f32,    // 均值
    m2: f32,      // 二阶矩（用于计算方差）
}

/// 相干门控滤波器
pub struct CoherenceGate {
    prev_phases: [f32; MAX_SC],      // 上一帧相位
    stats: WelfordStats,              // 在线统计
    initial_variance: f32,            // 初始方差快照
    variance_captured: bool,          // 是否已捕获初始方差
    gate: GateDecision,               // 当前门控状态
    low_count: u8,                    // 低相干性计数器
    high_count: u8,                   // 高相干性计数器
    initialized: bool,                // 初始化标志
    frame_count: u32,                 // 帧计数
    last_coherence: f32,              // 最后相干性分数
    last_zscore: f32,                 // 最后 Z-score
}
```

### 核心算法流程

#### 1. 相干性计算（Mean Phasor Magnitude）

```rust
// 计算相位差的单位相量
for i in 0..n_sc {
    let delta = phases[i] - self.prev_phases[i];
    sum_re += cosf(delta);
    sum_im += sinf(delta);
}

// 平均相量幅度即为相干性分数 [0, 1]
let coherence = sqrtf((sum_re / n) * (sum_re / n) + (sum_im / n) * (sum_im / n));
```

#### 2. Welford 在线统计更新

```rust
fn update(&mut self, x: f32) -> (f32, f32) {
    self.count += 1;
    let delta = x - self.mean;
    self.mean += delta / (self.count as f32);
    let delta2 = x - self.mean;
    self.m2 += delta * delta2;
    let var = if self.count > 1 { self.m2 / ((self.count - 1) as f32) } else { 0.0 };
    (self.mean, var)
}
```

#### 3. 门控状态转换逻辑

```rust
self.gate = match self.gate {
    GateDecision::Accept => {
        if self.low_count >= DEGRADE_COUNT { 
            GateDecision::PredictOnly 
        } else { 
            GateDecision::Accept 
        }
    }
    GateDecision::PredictOnly => {
        if self.high_count >= RECOVER_COUNT { 
            GateDecision::Accept 
        } else if below { 
            GateDecision::Reject 
        } else { 
            GateDecision::PredictOnly 
        }
    }
    // ...
};
```

### 关键常量定义

| 常量 | 值 | 说明 |
|------|-----|------|
| MAX_SC | 32 | 最大子载波数 |
| HIGH_THRESHOLD | 0.75 | 高相干性阈值 |
| LOW_THRESHOLD | 0.40 | 低相干性阈值 |
| DEGRADE_COUNT | 5 | 降级滞后计数 |
| RECOVER_COUNT | 10 | 恢复滞后计数 |
| VARIANCE_DRIFT_MULT | 4.0 | 方差漂移倍数阈值 |
| MIN_FRAMES_FOR_DRIFT | 50 | 漂移检测最小帧数 |

---

## 关键代码路径与文件引用

### 当前文件

- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/sig_coherence_gate.rs`

### 依赖关系

#### 外部依赖

- `libm::{cosf, sinf, sqrtf}`：无标准库数学函数

#### 模块注册

在 `lib.rs` 中注册：
```rust
// Signal Intelligence (wdp-sig-*, event IDs 680-727)
pub mod sig_coherence_gate;
```

事件类型定义在 `lib.rs` 的 `event_types` 模块：
```rust
// sig_coherence_gate (710-712)
pub const GATE_DECISION: i32 = 710;
pub const SIG_COHERENCE_SCORE: i32 = 711;
pub const RECALIBRATE_NEEDED: i32 = 712;
```

### 调用路径

```
Host (ESP32) -> WASM3 Interpreter -> on_frame() -> 
    CoherenceGate::process_frame() -> 
        - WelfordStats::update()
        - GateDecision state machine
        - Event emission
```

---

## 依赖与外部交互

### 输入接口

| 输入 | 类型 | 说明 |
|------|------|------|
| phases | `&[f32]` | 子载波相位数据（长度 2-32） |

### 输出接口

| 输出 | 类型 | 说明 |
|------|------|------|
| 返回值 | `&[(i32, f32)]` | 事件元组数组（event_id, value） |

### 事件输出格式

```rust
// 可能的输出事件
[(710, 2.0),   // GATE_DECISION: Accept
 (711, 0.85),  // COHERENCE_SCORE: 0.85
 (712, 0.12)]  // RECALIBRATE_NEEDED: variance (if triggered)
```

### 与 Host 的交互

该模块不直接调用 Host API，而是通过返回值将事件传递给调用者，由调用者通过 `csi_emit_event` 发送给 Host。

---

## 风险、边界与改进建议

### 已知风险

1. **静态事件缓冲区（Unsafe 代码）**
   ```rust
   static mut EVENTS: [(i32, f32); 3] = [(0, 0.0); 3];
   ```
   - 使用 `unsafe` 块访问静态可变变量
   - 假设单线程环境（WASM 单线程模型保证）
   - **风险**：如果未来支持多线程 WASM，会导致数据竞争

2. **浮点精度问题**
   - 使用 `libm` 库进行浮点运算，在极端输入下可能有精度损失
   - 方差计算中的除零保护（`stddev > 1e-6`）可能不够严格

3. **状态持久化**
   - 状态存储在结构体内，WASM 模块重启后状态丢失
   - 需要 Host 端配合进行状态保存/恢复

### 边界条件

| 边界 | 行为 |
|------|------|
| `phases.len() < 2` | 返回空事件数组 |
| `phases.len() > MAX_SC` | 截断到 32 个子载波 |
| 第一帧 | 仅初始化，不输出事件 |
| 方差为 0 | Z-score 设为 0 |

### 改进建议

1. **线程安全改进**
   ```rust
   // 建议使用 Cell/RefCell 替代 static mut
   use core::cell::RefCell;
   thread_local! {
       static EVENTS: RefCell<[(i32, f32); 3]> = RefCell::new([(0, 0.0); 3]);
   }
   ```

2. **配置参数外部化**
   - 当前阈值（HIGH_THRESHOLD、LOW_THRESHOLD 等）为编译时常量
   - 建议通过 Host API 允许运行时配置

3. **增加诊断信息**
   - 添加更多内部状态查询接口（如 `stats_mean()`、`drift_ratio()`）
   - 便于调试和性能监控

4. **优化内存布局**
   - `WelfordStats` 结构体可以压缩（count 用 u16 足够）
   - 考虑使用 `#[repr(C)]` 确保内存布局可预测

5. **测试覆盖**
   - 当前测试主要覆盖正常路径
   - 建议添加边界条件测试（如所有相位相同、所有相位随机）
   - 添加性能基准测试（确保 < 2ms 预算）

### 性能特征

- **时间复杂度**：O(n_sc) 每帧，n_sc ≤ 32
- **空间复杂度**：固定 ~400 字节（结构体大小）
- **典型执行时间**：< 1ms（ESP32-S3 @ 240MHz）

### 与其他模块的关系

- **上游**：通常由 `coherence.rs` 或主处理流程调用
- **下游**：门控决策可影响其他模块（如 `sig_flash_attention`、`sig_sparse_recovery`）是否处理该帧
- **协同**：与 `sig_temporal_compress` 配合，低质量帧可选择性跳过压缩
