# sig_sparse_recovery.rs 深度研究文档

## 场景与职责

`sig_sparse_recovery.rs` 是 WiFi-DensePose WASM Edge 模块中的信号智能组件，实现了**基于 ISTA（Iterative Shrinkage-Thresholding Algorithm）的稀疏子载波恢复**。该模块用于处理 CSI 帧中的空值/零值子载波（由硬件故障、多径零点或固件错误导致），通过 L1 最小化的稀疏恢复方法重建缺失的数据。

### 核心应用场景

1. **子载波丢失恢复**：修复由于硬件问题导致的零值子载波
2. **多径零点补偿**：恢复由于多径效应导致的信号零点
3. **固件错误处理**：补偿固件处理过程中的数据损坏
4. **数据质量提升**：提高下游处理模块的输入质量

### 部署环境

- **目标平台**：ESP32-S3 微控制器（WASM3 解释器）
- **编译目标**：`wasm32-unknown-unknown`
- **性能预算**：Heavy（< 10ms 每帧）
- **算法来源**：压缩感知（Compressed Sensing）ISTA 算法

---

## 功能点目的

### 1. 零值检测（Null Detection）

检测幅度低于 `NULL_THRESHOLD` (0.001) 的子载波：
```rust
if fabsf(amplitudes[i]) < NULL_THRESHOLD {
    null_mask[i] = true;
    null_count += 1;
}
```

### 2. 相关性模型学习

从有效帧中学习子载波间的相关性结构：
- 对角线：自相关（a_i × a_i）
- 左邻居：a_i × a_{i-1}
- 右邻居：a_i × a_{i+1}
- 使用 EMA 平滑更新

### 3. ISTA 稀疏恢复

迭代优化算法：
```
x_{k+1} = soft_threshold(x_k + step * A^T * (b - A*x_k), lambda)
```

其中：
- A：相关性矩阵（三对角近似）
- b：观测值（非空子载波）
- x：待恢复信号
- step：步长（0.05）
- lambda：L1 正则化参数（0.01）

### 4. 软阈值算子（Soft Thresholding）

```rust
S(x, t) = sign(x) * max(|x| - t, 0)
```

### 5. 事件输出

| 事件 ID | 名称 | 含义 |
|---------|------|------|
| 715 | RECOVERY_COMPLETE | 恢复完成（恢复的子载波数） |
| 716 | RECOVERY_ERROR | 恢复误差（L2 残差） |
| 717 | DROPOUT_RATE | 丢包率（每 20 帧） |

---

## 具体技术实现

### 关键数据结构

```rust
/// 稀疏子载波恢复引擎
pub struct SparseRecovery {
    /// 紧凑相关性估计：[MAX_SC][NEIGHBORS]
    /// 对于子载波 i：[corr(i,i-1), corr(i,i), corr(i,i+1)]
    correlation: [[f32; NEIGHBORS]; MAX_SC],
    /// 最近的有效幅度（作为参考）
    recent_valid: [f32; MAX_SC],
    /// 相关性模型是否已初始化
    initialized: bool,
    /// 摄入的有效帧数
    valid_frame_count: u32,
    /// 帧计数
    frame_count: u32,
    /// 最后观察到的丢包率
    last_dropout_rate: f32,
    /// 最后恢复的 L2 残差
    last_residual: f32,
    /// 最后恢复的子载波数
    last_recovered: u32,
}

/// 常量定义
const MAX_SC: usize = 32;           // 最大子载波数
const NULL_THRESHOLD: f32 = 0.001;  // 空值阈值
const MIN_DROPOUT_RATE: f32 = 0.10; // 最小丢包率触发恢复
const MAX_ITERATIONS: usize = 10;   // 最大 ISTA 迭代次数
const STEP_SIZE: f32 = 0.05;        // ISTA 步长
const LAMBDA: f32 = 0.01;           // L1 正则化参数
const CORR_ALPHA: f32 = 0.05;       // 相关性 EMA 因子
const NEIGHBORS: usize = 3;         // 每个子载波存储的邻居数
```

### 核心算法流程

#### 1. 软阈值算子

```rust
#[inline]
fn soft_threshold(x: f32, t: f32) -> f32 {
    let abs_x = fabsf(x);
    if abs_x <= t {
        0.0
    } else if x > 0.0 {
        abs_x - t
    } else {
        -(abs_x - t)
    }
}
```

#### 2. 相关性模型更新

```rust
fn update_correlation(&mut self, amplitudes: &[f32], n_sc: usize) {
    self.valid_frame_count += 1;
    
    for i in 0..n_sc {
        // 对角线（自相关）
        let self_prod = amplitudes[i] * amplitudes[i];
        self.correlation[i][1] = CORR_ALPHA * self_prod
            + (1.0 - CORR_ALPHA) * self.correlation[i][1];
        
        // 左邻居
        if i > 0 {
            let left_prod = amplitudes[i] * amplitudes[i - 1];
            self.correlation[i][0] = CORR_ALPHA * left_prod
                + (1.0 - CORR_ALPHA) * self.correlation[i][0];
        }
        
        // 右邻居
        if i + 1 < n_sc {
            let right_prod = amplitudes[i] * amplitudes[i + 1];
            self.correlation[i][2] = CORR_ALPHA * right_prod
                + (1.0 - CORR_ALPHA) * self.correlation[i][2];
        }
    }
    
    // 10 帧后标记为初始化完成
    if self.valid_frame_count >= 10 {
        self.initialized = true;
    }
}
```

#### 3. ISTA 恢复算法

```rust
fn ista_recover(&self, amplitudes: &mut [f32], null_mask: &[bool; MAX_SC], n_sc: usize) -> (u32, f32) {
    // 初始化：用最近有效值填充空值
    for i in 0..n_sc {
        if null_mask[i] {
            amplitudes[i] = self.recent_valid[i];
        }
    }
    
    // ISTA 迭代
    for _iter in 0..MAX_ITERATIONS {
        // 计算 A*x（三对角矩阵-向量乘积）
        let mut ax = [0.0f32; MAX_SC];
        for i in 0..n_sc {
            ax[i] = self.correlation[i][1] * amplitudes[i];  // 对角线
            if i > 0 {
                ax[i] += self.correlation[i][0] * amplitudes[i - 1];  // 左邻居
            }
            if i + 1 < n_sc {
                ax[i] += self.correlation[i][2] * amplitudes[i + 1];  // 右邻居
            }
        }
        
        // 计算残差 r = b - A*x（仅在观测位置）
        let mut residual = [0.0f32; MAX_SC];
        for i in 0..n_sc {
            if !null_mask[i] {
                residual[i] = amplitudes[i] - ax[i];
            }
        }
        
        // 计算 A^T * 残差（三对角转置 = 相同结构）
        let mut grad = [0.0f32; MAX_SC];
        for i in 0..n_sc {
            grad[i] = self.correlation[i][1] * residual[i];  // 对角线
            if i > 0 {
                grad[i] += self.correlation[i - 1][2] * residual[i - 1];  // 来自左邻居
            }
            if i + 1 < n_sc {
                grad[i] += self.correlation[i + 1][0] * residual[i + 1];  // 来自右邻居
            }
        }
        
        // 更新空值子载波：x <- S_lambda(x + step * grad)
        for i in 0..n_sc {
            if null_mask[i] {
                let updated = amplitudes[i] + STEP_SIZE * grad[i];
                amplitudes[i] = soft_threshold(updated, LAMBDA);
            }
        }
    }
    
    // 计算最终残差 L2 范数
    // ...
    (recovered_count, sqrtf(residual_sq))
}
```

#### 4. 主处理流程

```rust
pub fn process_frame(&mut self, amplitudes: &mut [f32]) -> &[(i32, f32)] {
    // 1. 检测空值子载波
    let dropout_rate = null_count as f32 / n_sc as f32;
    
    // 2. 如果无空值，更新相关性模型
    if null_count == 0 {
        self.update_correlation(amplitudes, n_sc);
        self.recent_valid = amplitudes.clone();
    }
    
    // 3. 检查是否触发恢复
    if dropout_rate < MIN_DROPOUT_RATE || !self.initialized {
        return &EVENTS[..n_events];  // 仅返回丢包率事件
    }
    
    // 4. 执行 ISTA 恢复
    let (recovered, residual) = self.ista_recover(amplitudes, &null_mask, n_sc);
    
    // 5. 发出恢复事件
    EVENTS[n_events] = (EVENT_RECOVERY_COMPLETE, recovered as f32);
    EVENTS[n_events + 1] = (EVENT_RECOVERY_ERROR, residual);
    
    &EVENTS[..n_events]
}
```

---

## 关键代码路径与文件引用

### 当前文件

- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/sig_sparse_recovery.rs`

### 依赖关系

#### 外部依赖

- `libm::{fabsf, sqrtf}`：无标准库数学函数

#### 模块注册

在 `lib.rs` 中注册：
```rust
// Signal Intelligence (wdp-sig-*, event IDs 680-727)
pub mod sig_sparse_recovery;
```

事件类型定义在 `lib.rs` 的 `event_types` 模块：
```rust
// sig_sparse_recovery (715-717)
pub const RECOVERY_COMPLETE: i32 = 715;
pub const RECOVERY_ERROR: i32 = 716;
pub const DROPOUT_RATE: i32 = 717;
```

### 调用路径

```
Host (ESP32) -> WASM3 Interpreter -> on_frame() -> 
    SparseRecovery::process_frame(amplitudes) -> 
        - null detection
        - correlation update (if no nulls)
        - ista_recover() (if dropout > threshold)
        - Event emission
```

---

## 依赖与外部交互

### 输入接口

| 输入 | 类型 | 说明 |
|------|------|------|
| amplitudes | `&mut [f32]` | 子载波幅度数据（会被修改） |

### 输出接口

| 输出 | 类型 | 说明 |
|------|------|------|
| 返回值 | `&[(i32, f32)]` | 事件元组数组 |
| amplitudes（修改） | `&mut [f32]` | 恢复后的幅度数据 |

### 事件输出格式

```rust
// 典型输出
[(717, 0.15),   // DROPOUT_RATE: 丢包率 15%
 (715, 3.0),    // RECOVERY_COMPLETE: 恢复了 3 个子载波
 (716, 0.02)]   // RECOVERY_ERROR: 残差 0.02
```

---

## 风险、边界与改进建议

### 已知风险

1. **相关性模型假设**
   - 使用三对角近似（仅相邻子载波相关）
   - 实际 CSI 可能有更复杂的相关性结构
   - 32×32 完整矩阵需要 1024 f32s，内存开销大

2. **ISTA 收敛性**
   - 固定 10 次迭代，可能不足或过度
   - 步长和正则化参数为固定值
   - 某些情况下可能不收敛

3. **空值检测阈值**
   - NULL_THRESHOLD = 0.001 为固定值
   - 不同硬件可能有不同的噪声基底

4. **静态事件缓冲区**
   ```rust
   static mut EVENTS: [(i32, f32); 3] = [(0, 0.0); 3];
   ```

### 边界条件

| 边界 | 行为 |
|------|------|
| `amplitudes.len() < 4` | 返回空事件数组 |
| `amplitudes.len() > MAX_SC` | 截断到 32 个子载波 |
| `dropout_rate < 10%` | 仅更新模型，不执行恢复 |
| `!initialized` | 仅更新模型，不执行恢复 |
| 所有子载波为空 | 使用 recent_valid 作为初始值 |

### 改进建议

1. **自适应迭代次数**
   - 根据残差变化动态调整迭代次数
   - 设置收敛阈值，提前退出

2. **更丰富的相关性模型**
   - 考虑使用 5-对角或 7-对角模型
   - 或稀疏矩阵表示（仅存储显著相关对）

3. **自适应阈值**
   - 根据历史数据动态调整 NULL_THRESHOLD
   - 使用噪声基底估计

4. **多种恢复算法选择**
   - ISTA 适合 L1 正则化
   - 可考虑 OMP（Orthogonal Matching Pursuit）作为备选
   - 根据数据特性自动选择

5. **恢复质量评估**
   - 添加恢复置信度估计
   - 残差过大时标记为不可靠

6. **在线学习改进**
   - 使用更复杂的相关性估计（如指数加权）
   - 考虑时变相关性（非平稳环境）

### 性能特征

- **时间复杂度**：
  - 空值检测：O(n)
  - 相关性更新：O(n)
  - ISTA 恢复：O(MAX_ITERATIONS × n) = O(10 × 32) = O(320)
  - 总计：O(1) 固定开销
- **空间复杂度**：~600 字节
- **典型执行时间**：5-10ms（ESP32-S3 @ 240MHz）

### 与其他模块的关系

- **上游**：接收原始或预处理后的幅度数据
- **下游**：
  - 恢复后的数据传递给 `sig_flash_attention`、`sig_mincut_person_match` 等模块
  - 恢复质量事件可用于 `sig_coherence_gate` 调整门控策略
- **协同**：
  - 与 `sig_coherence_gate` 配合：低相干性帧可能更容易出现空值
  - 与 `sig_temporal_compress` 配合：恢复后的数据更适合压缩

### 算法理论基础

**ISTA（Iterative Shrinkage-Thresholding Algorithm）**：

求解 L1 正则化最小二乘问题：
```
min_x ||Ax - b||² + λ||x||_1
```

迭代公式：
```
x_{k+1} = S_{λ/L}(x_k - (1/L) * A^T(Ax_k - b))
```

其中：
- L 是 Lipschitz 常数（步长取 1/L）
- S 是软阈值算子

**压缩感知（Compressed Sensing）**：
- 假设信号在某个基下是稀疏的
- 利用相关性结构作为感知矩阵 A
- 从欠采样观测中恢复完整信号
