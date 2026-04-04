# phase_align.rs 深度研究文档

## 场景与职责

`phase_align.rs` 实现 **ADR-029 Section 2.3** 定义的跨信道相位对齐功能。该模块解决 ESP32 信道跳变时的本振（LO）相位偏移问题：

1. **LO 相位偏移估计**：识别并量化信道跳变引入的相位旋转
2. **相位校正**：移除信道相关的相位偏移，产生相干的多频段观测
3. **静态子载波识别**：利用低方差子载波作为参考进行对齐

核心应用场景：
- ESP32 在 WiFi 信道 1/6/11 间跳变
- 每个信道引入不同的 LO 相位偏移 `delta_c`
- 观测相位 `phi_c = phi_body + delta_c`
- 目标是估计并移除 `delta_c`，恢复 `phi_body`

## 功能点目的

### 1. 相位对齐器 (`PhaseAligner`)

```rust
pub struct PhaseAligner {
    num_channels: usize,                // 预期信道数
    config: PhaseAlignConfig,           // 配置参数
    last_offsets: Vec<f32>,             // 上次估计的偏移量（弧度）
}
```

### 2. 对齐算法

基于静态子载波的迭代 Neumann 风格优化：
1. **静态子载波识别**：选择振幅方差最低的前 30% 子载波
2. **初始估计**：计算各信道与参考信道在静态子载波上的平均相位差
3. **迭代精化**：Neumann 风格残差校正直至收敛
4. **相位校正**：从各子载波减去估计的偏移量

### 3. 配置参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `max_iterations` | 20 | 最大迭代次数 |
| `tolerance` | 1e-4 | 收敛容差（弧度） |
| `static_fraction` | 0.3 | 静态子载波比例 |
| `min_static_subcarriers` | 5 | 最小静态子载波数 |

## 具体技术实现

### 关键数据结构

```rust
/// 相位对齐错误类型
#[derive(Debug, thiserror::Error)]
pub enum PhaseAlignError {
    #[error("No frames provided")]
    NoFrames,
    #[error("Need at least {needed} static subcarriers, found {found}")]
    InsufficientStatic { needed: usize, found: usize },
    #[error("Phase length {got} does not match expected {expected}")]
    PhaseLengthMismatch { expected: usize, got: usize },
    #[error("Phase alignment failed to converge after {iterations} iterations")]
    ConvergenceFailed { iterations: usize },
}

/// 对齐配置
#[derive(Debug, Clone)]
pub struct PhaseAlignConfig {
    pub max_iterations: usize,
    pub tolerance: f32,
    pub static_fraction: f32,
    pub min_static_subcarriers: usize,
}
```

### 核心算法流程

#### 1. 主对齐流程 (`align`)

```
输入: &[CanonicalCsiFrame]（每信道一帧）
    ↓
1. 验证非空
2. 单信道：直接返回（无需对齐）
3. 验证相位长度一致性
4. 识别静态子载波
    → 计算各子载波跨信道振幅方差
    → 排序选择方差最低的前 30%
5. 估计相位偏移
    → 初始估计：与参考信道的平均相位差
    → 迭代精化：Neumann 风格残差校正
6. 应用相位校正
    → 各子载波减去估计偏移
    → 相位缠绕到 [-π, π]
7. 返回校正后的帧
```

#### 2. 静态子载波识别

```rust
fn find_static_subcarriers(
    frames: &[CanonicalCsiFrame],
    config: &PhaseAlignConfig,
) -> Result<Vec<usize>, PhaseAlignError> {
    // 1. 计算各子载波跨信道振幅方差
    let variances: Vec<(usize, f32)> = (0..n_sub)
        .map(|s| {
            let mean = frames.iter().map(|f| f.amplitude[s]).sum() / n_ch;
            let var = frames.iter()
                .map(|f| (f.amplitude[s] - mean).powi(2))
                .sum() / n_ch;
            (s, var)
        })
        .collect();
    
    // 2. 按方差排序，选择最低的前 fraction
    variances.sort_by(|a, b| a.1.partial_cmp(&b.1).unwrap());
    let n_static = (n_sub as f32 * config.static_fraction).ceil() as usize;
    
    // 3. 验证最小数量
    if variances.len() < config.min_static_subcarriers {
        return Err(InsufficientStatic);
    }
    
    variances.iter().take(n_static).map(|(i, _)| *i).collect()
}
```

#### 3. 相位偏移估计（Neumann 风格）

```rust
fn estimate_phase_offsets(
    frames: &[CanonicalCsiFrame],
    static_indices: &[usize],
    config: &PhaseAlignConfig,
) -> Result<Vec<f32>, PhaseAlignError> {
    let n_ch = frames.len();
    let mut offsets = vec![0.0; n_ch];
    
    // 1. 初始估计：与参考信道的平均相位差
    let ref_mean = mean_phase_on_indices(&frames[0].phase, static_indices);
    for c in 1..n_ch {
        let ch_mean = mean_phase_on_indices(&frames[c].phase, static_indices);
        offsets[c] = wrap_phase(ch_mean - ref_mean);
    }
    
    // 2. 迭代精化
    for iter in 0..config.max_iterations {
        let mut max_update = 0.0;
        
        for c in 1..n_ch {
            // 计算残差：校正后相位应与参考信道匹配
            let mut residual_sum = 0.0;
            for &s in static_indices {
                let corrected = frames[c].phase[s] - offsets[c];
                let residual = wrap_phase(corrected - frames[0].phase[s]);
                residual_sum += residual;
            }
            let mean_residual = residual_sum / static_indices.len();
            
            // 阻尼更新
            let update = mean_residual * 0.5;
            offsets[c] = wrap_phase(offsets[c] + update);
            max_update = max_update.max(update.abs());
        }
        
        // 检查收敛
        if max_update < config.tolerance {
            return Ok(offsets);
        }
    }
    
    // 未收敛但返回最佳估计
    Ok(offsets)
}
```

#### 4. 环形均值计算

```rust
fn mean_phase_on_indices(phase: &[f32], indices: &[usize]) -> f32 {
    let mut sin_sum = 0.0;
    let mut cos_sum = 0.0;
    
    for &i in indices {
        if let Some(&p) = phase.get(i) {
            sin_sum += p.sin();
            cos_sum += p.cos();
        }
    }
    
    sin_sum.atan2(cos_sum)  // 环形均值
}
```

#### 5. 相位缠绕

```rust
fn wrap_phase(phase: f32) -> f32 {
    let mut p = phase % (2.0 * PI);
    if p > PI { p -= 2.0 * PI; }
    if p < -PI { p += 2.0 * PI; }
    p
}
```

### 复杂度分析

| 操作 | 时间复杂度 | 空间复杂度 |
|------|-----------|-----------|
| align (单信道) | O(n_sub) | O(n_sub) |
| find_static_subcarriers | O(n_ch × n_sub + n_sub log n_sub) | O(n_sub) |
| estimate_phase_offsets | O(max_iter × n_ch × n_static) | O(n_ch) |
| apply_phase_correction | O(n_ch × n_sub) | O(n_ch × n_sub) |

## 关键代码路径与文件引用

### 模块结构

```
phase_align.rs
├── Error Types
│   └── PhaseAlignError (4 variants)
├── Data Structures
│   ├── PhaseAlignConfig
│   └── PhaseAligner
├── Core Functions
│   ├── find_static_subcarriers
│   ├── estimate_phase_offsets
│   ├── apply_phase_correction
│   ├── mean_phase_on_indices
│   └── wrap_phase
└── Tests (15 test cases)
```

### 依赖关系

```
phase_align.rs
├── 输入依赖
│   └── CanonicalCsiFrame ← hardware_norm.rs
├── 输出使用
│   └── 校正后的 CanonicalCsiFrame → multiband.rs
└── 调用方
    └── RuvSensePipeline ← mod.rs
```

### 关键代码路径

```rust
// 1. 对齐路径
PhaseAligner::align(&[CanonicalCsiFrame])
    → validate inputs
    → find_static_subcarriers()
        → compute amplitude variances
        → sort and select top fraction
    → estimate_phase_offsets()
        → initial estimate (mean phase diff)
        → iterative refinement (Neumann-style)
    → apply_phase_correction()
        → subtract offsets
        → wrap_phase()
    → Vec<CanonicalCsiFrame>

// 2. 相位计算路径
mean_phase_on_indices()
    → sin/cos sum
    → atan2() [circular mean]

wrap_phase()
    → modulo 2π
    → adjust to [-π, π]
```

## 依赖与外部交互

### 输入依赖

| 类型 | 来源 | 用途 |
|------|------|------|
| `CanonicalCsiFrame` | `hardware_norm.rs` | 标准化 CSI 帧（振幅+相位） |

### 输出接口

| 类型 | 使用者 | 用途 |
|------|--------|------|
| `CanonicalCsiFrame` | `multiband.rs` | 对齐后的多频段数据 |
| `PhaseAlignError` | 调用方 | 错误处理 |

### 与 RuVector 集成

```
ruvector-solver::NeumannSolver
    ↓ 算法概念参考
estimate_phase_offsets() [本模块实现]
    ↓ O(sqrt(n)) 收敛
校正后的 CSI 帧
```

## 风险、边界与改进建议

### 当前风险

1. **静态子载波假设**
   - 假设静态子载波不受身体运动影响
   - 在强多径或快速运动场景可能失效
   - 建议：添加动态子载波选择验证

2. **收敛性保证**
   - Neumann 风格迭代不保证收敛
   - 当前实现即使未收敛也返回最佳估计
   - 建议：添加收敛失败警告/降级策略

3. **参考信道依赖**
   - 始终以信道 0 为参考
   - 若信道 0 数据损坏，整体对齐失败
   - 建议：实现参考信道自动选择

4. **相位缠绕误差累积**
   - 多次缠绕/解缠绕可能引入数值误差
   - 建议：使用双精度浮点数进行内部计算

5. **静态子载波数量敏感**
   - 最小 5 个子载波要求可能过高（56 子载波 × 30% ≈ 17）
   - 但在极端情况下可能不足
   - 建议：自适应调整 static_fraction

### 边界条件

| 边界 | 行为 |
|------|------|
| 空输入 | 返回 `PhaseAlignError::NoFrames` |
| 单信道 | 直接返回，偏移量设为 [0.0] |
| 相位长度不匹配 | 返回 `PhaseLengthMismatch` |
| 静态子载波不足 | 返回 `InsufficientStatic` |
| 未收敛 | 返回最佳估计（不报错） |
| 相位超出 [-π, π] | 自动缠绕到范围内 |

### 改进建议

1. **自适应静态子载波比例**
   ```rust
   impl PhaseAlignConfig {
       pub fn adaptive_static_fraction(
           &self,
           variance_distribution: &[f32],
       ) -> f32 {
           // 根据方差分布动态调整比例
           // 高方差场景增加比例以获得更多参考点
       }
   }
   ```

2. **参考信道选择**
   ```rust
   fn select_reference_channel(frames: &[CanonicalCsiFrame]) -> usize {
       // 选择相位方差最低的信道作为参考
       // 提高对齐鲁棒性
   }
   ```

3. **收敛监控**
   ```rust
   pub struct ConvergenceMetrics {
       pub iterations: usize,
       pub final_residual: f32,
       pub converged: bool,
       pub convergence_history: Vec<f32>,
   }
   ```

4. **质量评估**
   ```rust
   pub fn alignment_quality(
       &self,
       original: &[CanonicalCsiFrame],
       aligned: &[CanonicalCsiFrame],
   ) -> f32 {
       // 计算对齐前后跨信道相位方差改善
       // 返回质量分数 0.0 - 1.0
   }
   ```

5. **双精度内部计算**
   ```rust
   fn estimate_phase_offsets_f64(
       frames: &[CanonicalCsiFrame],
       ...
   ) -> Vec<f64> {
       // 使用 f64 进行迭代计算
       // 最后转换回 f32
   }
   ```

6. **并行优化**
   ```rust
   // 各信道偏移估计相互独立，可并行
   for c in 1..n_ch {
       // 使用 rayon 并行迭代
   }
   ```

### 测试覆盖

模块包含 15 个单元测试，覆盖：
- 单信道无变化路径
- 空帧错误
- 相位长度不匹配错误
- 相同信道零偏移
- 已知偏移校正验证
- 相位缠绕边界值
- 环形均值计算
- 空索引处理
- 最后偏移量访问
- 自定义配置
- 三信道对齐
- 默认配置值
- 振幅保持验证

**测试缺口**：
- 缺乏未收敛场景测试
- 缺乏噪声信道测试
- 缺乏大规模信道测试（>8 信道）
- 缺乏实时性能基准测试
