# WiFi-DensePose WASM Edge - lrn_anomaly_attractor.rs 深度研究文档

## 场景与职责

`lrn_anomaly_attractor.rs` 是基于吸引子动力学理论的异常检测模块，属于 ADR-041 Category 7 "Adaptive Learning" 子类别。该模块将 CSI（Channel State Information）数据建模为 4D 动态系统，通过分析系统轨迹的混沌特性来识别环境异常。

### 核心职责
1. **动态系统建模**：将房间 CSI 数据映射为 4D 状态向量（相位均值、幅度均值、方差、运动能量）
2. **吸引子分类**：识别点吸引子（空房间）、极限环（周期性运动）、奇异吸引子（混沌/人员活动）
3. **李雅普诺夫指数计算**：量化系统混沌程度，lambda > 0 表示混沌，lambda < 0 表示稳定
4. **盆地偏离检测**：检测轨迹偏离已学习吸引子盆地的情况，识别异常事件

### 应用场景
- **空房间检测**：点吸引子状态表示无人员活动
- **HVAC/机械监控**：极限环识别周期性环境变化
- **人员活动监控**：奇异吸引子表示正常人员活动
- **异常入侵检测**：盆地偏离事件指示环境突变

---

## 功能点目的

### 1. 4D 状态空间构建

```rust
type StateVec = [f32; STATE_DIM];  // [mean_phase, mean_amp, variance, motion_energy]
```

从 CSI 数据提取的 4 维状态：
- **mean_phase**: 子载波相位平均值（反映整体相位漂移）
- **mean_amp**: 子载波幅度平均值（反映信号强度）
- **variance**: 幅度方差（反映多径分布变化）
- **motion_energy**: 运动能量（来自 Tier 2 DSP）

### 2. 吸引子分类体系

```rust
pub enum AttractorType {
    Unknown = 0,
    PointAttractor = 1,      // 固定点 — 空房间，无动态
    LimitCycle = 2,          // 周期轨道 — HVAC、机械、规律运动
    StrangeAttractor = 3,    // 有界非周期 — 有人房间、人类活动
}
```

**分类依据**：基于最大李雅普诺夫指数的阈值判断
- `lambda < -0.01`: 点吸引子（稳定收敛）
- `-0.01 <= lambda < 0.01`: 极限环（周期性）
- `lambda >= 0.01`: 奇异吸引子（混沌）

### 3. 李雅普诺夫指数计算

```
lambda = (1/N) * sum(log(|delta_n+1| / |delta_n|))
```

实现原理：
1. 计算相邻状态向量间的欧氏距离（delta）
2. 取相邻 delta 比值的 log
3. 累积平均得到最大李雅普诺夫指数估计

**物理意义**：
- `lambda > 0`: 相邻轨迹指数分离（混沌/蝴蝶效应）
- `lambda < 0`: 相邻轨迹收敛（稳定）
- `lambda ≈ 0`: 轨迹保持恒定距离（周期性）

### 4. 盆地偏离检测

```rust
const BASIN_DEPARTURE_MULT: f32 = 3.0;  // 偏离阈值倍数
```

检测逻辑：
1. 学习阶段记录最大半径（状态到中心的最大距离）
2. 运行时计算当前状态到中心的距离
3. 如果 `distance > radius * 3.0` 触发盆地偏离事件
4. 100 帧冷却期避免事件泛滥

---

## 具体技术实现

### 1. 核心数据结构

```rust
pub struct AttractorDetector {
    // 轨迹缓冲区（循环，128点 × 4D）
    trajectory: [StateVec; TRAJ_LEN],  // 128 × 4 × 4 bytes = 2KB
    traj_idx: usize,
    traj_len: usize,

    // 学习到的吸引子特征
    center: StateVec,        // EMA 平滑的中心点
    radius: f32,            // 学习到的最大半径

    // 李雅普诺夫计算
    lyapunov_sum: f64,      // 使用 f64 避免精度损失
    lyapunov_count: u32,

    // 状态
    attractor_type: AttractorType,
    initialized: bool,      // 学习是否完成
    frame_count: u32,
    cooldown: u16,          // 事件冷却

    // 前一帧状态（用于 delta 计算）
    prev_state: StateVec,
    prev_delta_mag: f32,
}
```

### 2. 状态构建算法

```rust
fn build_state(phases: &[f32], amplitudes: &[f32], motion_energy: f32, n_sc: usize) -> StateVec {
    // 1. 计算相位均值
    let mut mean_phase = 0.0f32;
    for i in 0..n_sc { mean_phase += phases[i]; }
    mean_phase /= n_sc as f32;

    // 2. 计算幅度均值
    let mut mean_amp = 0.0f32;
    for i in 0..n_sc { mean_amp += amplitudes[i]; }
    mean_amp /= n_sc as f32;

    // 3. 计算幅度方差
    let mut var = 0.0f32;
    for i in 0..n_sc {
        let d = amplitudes[i] - mean_amp;
        var += d * d;
    }
    var /= n_sc as f32;

    [mean_phase, mean_amp, var, motion_energy]
}
```

**时间复杂度**: O(n_sc)，n_sc 为子载波数量（通常 8-32）

### 3. 李雅普诺夫指数计算流程

```rust
// 每帧执行
if self.frame_count > 1 {
    let delta_mag = vec_distance(&state, &self.prev_state);
    if self.prev_delta_mag > MIN_DELTA && delta_mag > MIN_DELTA {
        let ratio = delta_mag / self.prev_delta_mag;
        self.lyapunov_sum += logf(ratio) as f64;  // libm::logf
        self.lyapunov_count += 1;
    }
    self.prev_delta_mag = delta_mag;
}
```

**关键常量**：
- `MIN_DELTA = 1.0e-8`: 避免 log(0) 数值问题
- 使用 `f64` 累加以减少浮点误差

### 4. 中心点 EMA 更新

```rust
const CENTER_ALPHA: f32 = 0.01;  // EMA 平滑因子

if self.frame_count <= 1 {
    self.center = state;
} else {
    for d in 0..STATE_DIM {
        self.center[d] = CENTER_ALPHA * state[d] + (1.0 - CENTER_ALPHA) * self.center[d];
    }
}
```

EMA（指数移动平均）确保中心点平滑跟踪环境漂移。

### 5. 学习阶段逻辑

```rust
const MIN_FRAMES_FOR_CLASSIFICATION: u32 = 200;  // 10秒 @ 20Hz

if !self.initialized {
    // 跟踪最大半径
    let dist = vec_distance(&state, &self.center);
    if dist > self.radius { self.radius = dist; }

    // 满足条件后完成学习
    if self.frame_count >= MIN_FRAMES_FOR_CLASSIFICATION && self.lyapunov_count > 0 {
        self.initialized = true;
        let lambda = self.lyapunov_exponent();
        self.attractor_type = classify_attractor(lambda);
        
        // 确保最小半径避免误报
        if self.radius < 0.01 { self.radius = 0.01; }
        
        // 发射学习完成事件
        return &[(EVENT_LEARNING_COMPLETE, 1.0),
                 (EVENT_ATTRACTOR_TYPE, self.attractor_type as u8 as f32),
                 (EVENT_LYAPUNOV_EXPONENT, lambda)];
    }
    return &[];
}
```

### 6. 欧氏距离计算

```rust
fn vec_distance(a: &StateVec, b: &StateVec) -> f32 {
    let mut sum = 0.0f32;
    for d in 0..STATE_DIM {
        let diff = a[d] - b[d];
        sum += diff * diff;
    }
    sqrtf(sum)  // libm::sqrtf
}
```

---

## 关键代码路径与文件引用

### 调用链

```
lib.rs::on_frame()
    ↓
AttractorDetector::process_frame(phases, amplitudes, motion_energy)
    ├── build_state()           [line 269-295]
    ├── vec_distance()          [line 298-305]
    ├── classify_attractor()    [line 308-316]
    └── 事件发射
        ├── EVENT_LEARNING_COMPLETE  (738)
        ├── EVENT_ATTRACTOR_TYPE     (735)
        ├── EVENT_LYAPUNOV_EXPONENT  (736)
        └── EVENT_BASIN_DEPARTURE    (737)
```

### 关键常量定义

| 常量 | 值 | 说明 |
|------|-----|------|
| `TRAJ_LEN` | 128 | 轨迹缓冲区长度 |
| `STATE_DIM` | 4 | 状态向量维度 |
| `MIN_FRAMES_FOR_CLASSIFICATION` | 200 | 最小学习帧数 |
| `LYAPUNOV_STABLE_UPPER` | -0.01 | 稳定吸引子上界 |
| `LYAPUNOV_PERIODIC_UPPER` | 0.01 | 周期吸引子上界 |
| `BASIN_DEPARTURE_MULT` | 3.0 | 盆地偏离倍数阈值 |
| `CENTER_ALPHA` | 0.01 | EMA 平滑因子 |
| `MIN_DELTA` | 1.0e-8 | 最小 delta 值 |
| `DEPARTURE_COOLDOWN` | 100 | 偏离事件冷却帧数 |

### 依赖关系

```rust
use libm::{logf, sqrtf};  // no_std 数学函数
```

**外部依赖**：
- `libm`: 提供 `logf`, `sqrtf` 等数学函数

**内部依赖**：
- 被 `lib.rs` 声明为模块：`pub mod lrn_anomaly_attractor;`
- 事件 ID 定义在 `lib.rs` event_types 模块

---

## 依赖与外部交互

### 1. Host API 交互

通过 `lib.rs` 导入的 Host 函数获取输入：
- `csi_get_phase()` - 相位数据
- `csi_get_amplitude()` - 幅度数据
- `csi_get_motion_energy()` - 运动能量

通过 `lib.rs::emit()` 输出事件：
- 事件 ID 735-738 发射到主机

### 2. 模块间交互

| 模块 | 交互方式 | 说明 |
|------|----------|------|
| `lib.rs` | 模块声明 | `pub mod lrn_anomaly_attractor;` |
| `lrn_meta_adapt.rs` | 潜在集成 | 元学习可调整本模块阈值 |
| `sig_coherence_gate.rs` | 互补功能 | 相干性门控可过滤低质量输入 |

### 3. 测试依赖

```rust
#[cfg(test)]
mod tests {
    use super::*;
    // 单元测试覆盖初始化、状态构建、距离计算、分类、学习、偏离检测
}
```

---

## 风险、边界与改进建议

### 1. 数值稳定性风险

**风险点**：
- `logf(ratio)` 当 ratio 接近 0 时可能产生大负数
- `sqrtf` 输入为负（理论上不可能，但浮点误差可能导致）

**缓解措施**：
- `MIN_DELTA` 常量防止除以零
- 状态向量使用 `f32`，李雅普诺夫累加使用 `f64`

### 2. 学习阶段边界

| 边界条件 | 行为 |
|----------|------|
| 帧数 < 200 | 不分类，持续学习 |
| 恒定输入 | Lyapunov 计数不增加（delta 为 0）|
| 半径 < 0.01 | 强制设为 0.01 |

**潜在问题**：
- 恒定输入导致无法完成学习（lyapunov_count = 0）
- 测试中使用 `tiny = (i as f32) * 1e-5` 添加微扰解决

### 3. 性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 内存占用 | ~2KB | 轨迹缓冲区 |
| 每帧计算 | O(n_sc) | 子载波数量线性 |
| 预算等级 | S (Standard) | < 5ms |
| 学习时长 | 10秒 | @ 20Hz |

### 4. 已知限制

1. **固定维度**：4D 状态空间可能不足以捕捉复杂动态
2. **全局阈值**：Lyapunov 阈值 (-0.01, 0.01) 可能不适用于所有环境
3. **单吸引子假设**：假设环境只有一个主导吸引子
4. **无在线适应**：学习完成后参数固定（可与 `lrn_meta_adapt` 集成改进）

### 5. 改进建议

#### 短期
1. **自适应阈值**：根据环境噪声动态调整 Lyapunov 阈值
2. **多尺度分析**：同时维护短/长窗口的吸引子特征
3. **输入验证**：检查 `phases` 和 `amplitudes` 长度一致性

#### 中期
1. **多吸引子支持**：检测和跟踪多个共存吸引子
2. **在线再学习**：检测到持续偏离时触发重新学习
3. **与元学习集成**：`lrn_meta_adapt` 调整 `BASIN_DEPARTURE_MULT`

#### 长期
1. **高维嵌入**：使用延迟嵌入技术重构更高维相空间
2. **谱分析**：结合 FFT 分析周期性成分
3. **预测能力**：利用吸引子结构进行短期状态预测

### 6. 测试覆盖分析

| 测试 | 覆盖功能 |
|------|----------|
| `test_new_state` | 初始化状态验证 |
| `test_build_state` | 状态向量构建 |
| `test_vec_distance` | 欧氏距离计算 |
| `test_classify_attractor` | 吸引子分类逻辑 |
| `test_stable_room_point_attractor` | 稳定环境学习 |
| `test_basin_departure` | 盆地偏离检测 |

**测试缺口**：
- 极限环场景测试
- 高负载性能测试
- 数值边界测试（极大/极小值）

### 7. 集成示例

```rust
// 在 lib.rs 或其他模块中使用
use wifi_densepose_wasm_edge::lrn_anomaly_attractor::AttractorDetector;

static mut ATTRACTOR_DET: AttractorDetector = AttractorDetector::new();

fn on_frame(phases: &[f32], amplitudes: &[f32], motion: f32) {
    let det = unsafe { &mut *core::ptr::addr_of_mut!(ATTRACTOR_DET) };
    let events = det.process_frame(phases, amplitudes, motion);
    
    for (event_id, value) in events {
        emit(event_id, value);
    }
}
```

---

## 附录：数学原理

### 李雅普诺夫指数定义

对于动态系统 dx/dt = f(x)，李雅普诺夫指数定义为：

```
λ = lim_{t→∞} lim_{δx₀→0} (1/t) * ln(|δx(t)| / |δx₀|)
```

其中 δx₀ 是初始微小扰动，δx(t) 是 t 时刻的扰动。

### 吸引子类型与物理对应

| 吸引子类型 | λ 特征 | 物理场景 | CSI 表现 |
|------------|--------|----------|----------|
| 点吸引子 | λ < 0 | 空房间 | 信号稳定，微小噪声 |
| 极限环 | λ ≈ 0 | HVAC 运行 | 周期性相位变化 |
| 奇异吸引子 | λ > 0 | 人员活动 | 复杂非周期相位变化 |

---

*文档版本: 1.0*
*研究日期: 2026-04-05*
*对应代码版本: wifi-densepose-wasm-edge v0.3.0*
