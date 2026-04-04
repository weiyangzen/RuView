# sig_optimal_transport.rs 深度研究文档

## 场景与职责

`sig_optimal_transport.rs` 是 WiFi-DensePose WASM Edge 模块中的信号智能组件，实现了**基于 Sliced Wasserstein 距离的几何运动检测**。该模块通过计算 CSI 幅度分布之间的最优传输距离，检测环境中的"微妙运动"——即 Wasserstein 距离升高但总方差保持稳定的情况，这种特征通常对应于人体的微小动作（如呼吸、手指移动等）。

### 核心应用场景

1. **微妙运动检测**：检测幅度变化小但分布形状变化的运动
2. **分布偏移检测**：识别 CSI 幅度分布的显著变化
3. **环境稳定性监控**：区分环境变化（方差变化）和人体运动（分布偏移）
4. **辅助存在检测**：在总能量不变的情况下检测存在性

### 部署环境

- **目标平台**：ESP32-S3 微控制器（WASM3 解释器）
- **编译目标**：`wasm32-unknown-unknown`
- **性能预算**：Standard（< 5ms 每帧）
- **算法来源**：Sliced Wasserstein Distance 近似算法

---

## 功能点目的

### 1. Sliced Wasserstein 距离计算

通过 4 个固定随机投影方向计算 1D Wasserstein 距离：
- 将高维分布投影到 1D 直线
- 计算排序后分布的 L1 距离
- 平均多个投影的结果

### 2. 微妙运动检测逻辑

```
微妙运动条件：
- Wasserstein 距离 > WASS_SUBTLE (0.10)
- 方差变化率 < VAR_STABLE (0.15)
- 连续满足 SUBTLE_DEB (5) 帧
```

### 3. 分布偏移检测

```
分布偏移条件：
- Wasserstein 距离 > WASS_SHIFT (0.25)
- 连续满足 SHIFT_DEB (3) 帧
```

### 4. 事件输出

| 事件 ID | 名称 | 含义 |
|---------|------|------|
| 725 | WASSERSTEIN_DISTANCE | Wasserstein 距离（每 5 帧） |
| 726 | DISTRIBUTION_SHIFT | 分布偏移检测 |
| 727 | SUBTLE_MOTION | 微妙运动检测 |

---

## 具体技术实现

### 关键数据结构

```rust
/// Sliced Wasserstein 运动检测器
pub struct OptimalTransportDetector {
    prev_amps: [f32; MAX_SC],      // 上一帧幅度
    smoothed_dist: f32,             // EMA 平滑距离
    smoothed_var: f32,              // EMA 平滑方差
    prev_var: f32,                  // 上一帧方差
    initialized: bool,              // 初始化标志
    frame_count: u32,               // 帧计数
    shift_streak: u8,               // 偏移连续计数
    subtle_streak: u8,              // 微妙运动连续计数
}

/// 常量定义
const MAX_SC: usize = 32;        // 最大子载波数
const N_PROJ: usize = 4;         // 投影方向数
const ALPHA: f32 = 0.15;         // 距离 EMA 因子
const VAR_ALPHA: f32 = 0.1;      // 方差 EMA 因子
const WASS_SHIFT: f32 = 0.25;    // 分布偏移阈值
const WASS_SUBTLE: f32 = 0.10;   // 微妙运动阈值
const VAR_STABLE: f32 = 0.15;    // 方差稳定阈值
const SHIFT_DEB: u8 = 3;         // 偏移去抖帧数
const SUBTLE_DEB: u8 = 5;        // 微妙运动去抖帧数
```

### 核心算法流程

#### 1. 确定性投影方向生成（编译期）

```rust
const PROJ: [[f32; MAX_SC]; N_PROJ] = gen_proj();

const fn gen_proj() -> [[f32; MAX_SC]; N_PROJ] {
    let seeds = [42u32, 137, 2718, 31415];
    let mut dirs = [[0.0f32; MAX_SC]; N_PROJ];
    let mut p = 0;
    while p < N_PROJ {
        let mut st = seeds[p];
        let mut raw = [0.0f32; MAX_SC];
        let mut i = 0;
        // LCG PRNG
        while i < MAX_SC {
            st = st.wrapping_mul(1103515245).wrapping_add(12345) & 0x7FFF_FFFF;
            raw[i] = (st as f32 / 1_073_741_823.0) * 2.0 - 1.0;
            i += 1;
        }
        // L2 归一化（Newton-Raphson sqrt）
        let mut sq = 0.0f32;
        i = 0; while i < MAX_SC { sq += raw[i] * raw[i]; i += 1; }
        let mut norm = sq * 0.5;
        if norm < 1e-9 { norm = 1.0; }
        let mut k = 0; while k < 6 { norm = 0.5 * (norm + sq / norm); k += 1; }
        i = 0; while i < MAX_SC { dirs[p][i] = raw[i] / norm; i += 1; }
        p += 1;
    }
    dirs
}
```

#### 2. Shell Sort（Ciura 间隙序列）

```rust
fn shell_sort(a: &mut [f32], n: usize) {
    // Ciura gap sequence: [10, 4, 1]
    const GAPS: [usize; 4] = [10, 4, 1, 0];
    let mut gi = 0;
    while gi < 3 {
        let gap = GAPS[gi];
        if gap >= n { gi += 1; continue; }
        let mut i = gap;
        while i < n {
            let k = a[i];
            let mut j = i;
            while j >= gap && a[j - gap] > k {
                a[j] = a[j - gap];
                j -= gap;
            }
            a[j] = k;
            i += 1;
        }
        gi += 1;
    }
}
```

**复杂度分析**：
- 对于 n=32，Shell Sort 最坏情况 ~128 次比较
- 相比插入排序的 ~1024 次，效率提升 8 倍
- 每帧 8 次排序（4 投影 × 2 分布）

#### 3. Sliced Wasserstein 距离计算

```rust
fn sliced_w(cur: &[f32], prev: &[f32], n: usize) -> f32 {
    let mut total = 0.0f32;
    let mut p = 0;
    while p < N_PROJ {
        let mut pc = [0.0f32; MAX_SC];
        let mut pp = [0.0f32; MAX_SC];
        let mut i = 0;
        // 投影
        while i < n { 
            pc[i] = cur[i] * PROJ[p][i]; 
            pp[i] = prev[i] * PROJ[p][i]; 
            i += 1; 
        }
        // 排序
        shell_sort(&mut pc, n);
        shell_sort(&mut pp, n);
        // 1D Wasserstein = 排序后 L1 距离
        total += Self::w1_sorted(&pc, &pp, n);
        p += 1;
    }
    total / N_PROJ as f32  // 平均
}

fn w1_sorted(a: &[f32], b: &[f32], n: usize) -> f32 {
    if n == 0 { return 0.0; }
    let mut s = 0.0f32;
    let mut i = 0; while i < n { s += fabsf(a[i] - b[i]); i += 1; }
    s / n as f32
}
```

#### 4. 事件检测逻辑

```rust
// 分布偏移检测
if self.smoothed_dist > WASS_SHIFT {
    self.shift_streak = self.shift_streak.saturating_add(1);
    if self.shift_streak >= SHIFT_DEB && ne < 4 {
        EV[ne] = (EVENT_DISTRIBUTION_SHIFT, self.smoothed_dist);
        ne += 1;
        self.shift_streak = 0;  // 重置
    }
} else { self.shift_streak = 0; }

// 微妙运动检测
let vc = if self.prev_var > 1e-6 { 
    fabsf(self.smoothed_var - self.prev_var) / self.prev_var 
} else { 0.0 };

if self.smoothed_dist > WASS_SUBTLE && vc < VAR_STABLE {
    self.subtle_streak = self.subtle_streak.saturating_add(1);
    if self.subtle_streak >= SUBTLE_DEB && ne < 4 {
        EV[ne] = (EVENT_SUBTLE_MOTION, self.smoothed_dist);
        ne += 1;
        self.subtle_streak = 0;
    }
} else { self.subtle_streak = 0; }
```

---

## 关键代码路径与文件引用

### 当前文件

- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/sig_optimal_transport.rs`

### 依赖关系

#### 外部依赖

- `libm::fabsf`：无标准库绝对值函数

#### 模块注册

在 `lib.rs` 中注册：
```rust
// Signal Intelligence (wdp-sig-*, event IDs 680-727)
pub mod sig_optimal_transport;
```

事件类型定义在 `lib.rs` 的 `event_types` 模块：
```rust
// sig_optimal_transport (725-727)
pub const WASSERSTEIN_DISTANCE: i32 = 725;
pub const DISTRIBUTION_SHIFT: i32 = 726;
pub const SUBTLE_MOTION: i32 = 727;
```

### 调用路径

```
Host (ESP32) -> WASM3 Interpreter -> on_frame() -> 
    OptimalTransportDetector::process_frame(amplitudes) -> 
        - variance calculation
        - sliced_w() -> shell_sort() + w1_sorted()
        - EMA smoothing
        - shift/subtle detection
        - Event emission
```

---

## 依赖与外部交互

### 输入接口

| 输入 | 类型 | 说明 |
|------|------|------|
| amplitudes | `&[f32]` | 子载波幅度数据 |

### 输出接口

| 输出 | 类型 | 说明 |
|------|------|------|
| 返回值 | `&[(i32, f32)]` | 事件元组数组 |

### 事件输出格式

```rust
// 典型输出
[(725, 0.15),   // WASSERSTEIN_DISTANCE: 距离值
 (726, 0.28),   // DISTRIBUTION_SHIFT: 分布偏移检测
 (727, 0.12)]   // SUBTLE_MOTION: 微妙运动检测
```

---

## 风险、边界与改进建议

### 已知风险

1. **固定投影方向**
   - 使用 4 个固定的伪随机投影方向
   - 可能无法捕捉所有分布变化方向
   - 投影质量依赖于 LCG 种子选择

2. **排序开销**
   - 每帧 8 次 Shell Sort（n=32）
   - 虽然优化过，但在高频场景下仍可能成为瓶颈

3. **阈值敏感性**
   - WASS_SHIFT (0.25) 和 WASS_SUBTLE (0.10) 为固定值
   - 不同环境（办公室/家庭/工业）可能需要不同阈值

4. **静态事件缓冲区**
   ```rust
   static mut EV: [(i32, f32); 4] = [(0, 0.0); 4];
   ```

### 边界条件

| 边界 | 行为 |
|------|------|
| `amplitudes.len() < 2` | 返回空事件数组 |
| `amplitudes.len() > MAX_SC` | 截断到 32 个子载波 |
| 第一帧 | 仅初始化，不输出事件 |
| 方差为 0 | 变化率设为 0 |

### 改进建议

1. **自适应投影**
   - 根据数据分布动态选择投影方向
   - 使用 PCA 主成分作为投影方向

2. **快速近似排序**
   - 对于 n=32，考虑使用计数排序（如果值域有限）
   - 或使用部分排序（只找中位数而非完全排序）

3. **自适应阈值**
   - 根据历史距离分布动态调整阈值
   - 使用滑动窗口统计（均值 + k*标准差）

4. **多尺度分析**
   - 对不同频段（子载波范围）分别计算距离
   - 捕捉不同尺度的运动特征

5. **与方差检测结合**
   - 当前微妙运动检测使用方差变化率
   - 可结合其他统计量（如偏度、峰度）提高鲁棒性

### 性能特征

- **时间复杂度**：
  - 方差计算：O(n)
  - Sliced Wasserstein：O(N_PROJ × (n + n log n)) ≈ O(4 × 32 × 5) = O(640)
  - 总计：O(1) 固定开销
- **空间复杂度**：~500 字节
- **典型执行时间**：3-5ms（ESP32-S3 @ 240MHz）

### 与其他模块的关系

- **上游**：接收预处理后的幅度数据
- **下游**：
  - 微妙运动事件可触发 `med_respiratory_distress` 进行呼吸分析
  - 分布偏移可与 `sig_coherence_gate` 配合判断数据质量
- **协同**：
  - 与 `sig_flash_attention` 配合：注意力定位 + 运动检测
  - 与 `sig_mincut_person_match` 配合：身份跟踪 + 运动验证

### 算法理论基础

**Sliced Wasserstein Distance**：
```
SW_2(μ, ν) = ∫_{S^{d-1}} W_2(μ_θ, ν_θ) dθ
```
其中：
- μ, ν 是两个概率分布
- θ 是投影方向（单位球面上的点）
- μ_θ, ν_θ 是投影后的 1D 分布
- W_2 是 2-Wasserstein 距离

**1D Wasserstein 计算**：
对于已排序的分布，W_1 = (1/n) × Σ|a_i - b_i|

**优势**：
- 比高维 Wasserstein 计算快得多
- 保持分布的几何特性
- 适合嵌入式设备
