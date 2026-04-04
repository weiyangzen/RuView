# WiFi-DensePose WASM Edge - lrn_ewc_lifelong.rs 深度研究文档

## 场景与职责

`lrn_ewc_lifelong.rs` 实现了弹性权重巩固（Elastic Weight Consolidation, EWC）算法，是 ADR-041 Category 7 "Adaptive Learning" 子类别中的终身学习模块。该模块使 ESP32-S3 能够在不遗忘先前知识的情况下顺序学习多个任务（如不同房间布局）。

### 核心职责
1. **灾难性遗忘防护**：通过 EWC 正则化防止新任务覆盖旧知识
2. **任务边界检测**：自动识别何时进入新任务环境
3. **Fisher 信息估计**：评估每个参数对先前任务的重要性
4. **在线学习**：每帧更新少量参数，适应边缘设备约束

### 应用场景
- **多房间部署**：学习不同房间的 occupancy 模式而不互相干扰
- **环境适应**：适应季节性变化（家具移动、装修）
- **持续优化**：根据用户反馈持续改进预测
- **个性化模型**：为不同用户/场景维护独立知识

---

## 功能点目的

### 1. EWC 核心机制

**问题**：标准梯度下降学习新任务时会覆盖对旧任务重要的参数——"灾难性遗忘"。

**EWC 解决方案**：
```
L_total = L_current + (lambda/2) * Σ F_i * (θ_i - θ_i*)²
```

其中：
- `L_current`：当前任务的 MSE 损失
- `F_i`：Fisher 信息（参数重要性）
- `θ_i*`：先前任务结束时的参数值
- `lambda = 1000`：正则化强度

**直观理解**：
- 重要参数（高 F_i）偏离 θ_i* 时受到大惩罚
- 不重要参数（低 F_i）可自由调整以适应新任务

### 2. Fisher 信息估计

Fisher 信息矩阵对角线近似：
```
F_i = E[(∂log p / ∂θ_i)²] ≈ running_average(gradient_i²)
```

实现方式：
1. 每帧计算损失对每个参数的梯度
2. 梯度平方累积到 `grad_accum`
3. 使用 EMA 平滑：`F_new = α * grad² + (1-α) * F_old`

### 3. 任务边界检测

自动检测新任务的条件：
- 连续 100 帧（STABLE_FRAMES_THRESHOLD）
- 损失低于阈值（STABLE_LOSS_THRESHOLD = 0.1）

满足条件时：
1. 快照当前参数为 θ_star
2. 从累积梯度更新 Fisher 信息
3. 重置累积器，递增任务计数

### 4. 有限差分梯度估计

由于无自动微分，使用有限差分：
```
∂L/∂θ_i ≈ (L(θ_i + ε) - L(θ_i)) / ε
```

优化：每帧只更新 4 个参数（PARAMS_PER_FRAME），轮询调度。

---

## 具体技术实现

### 1. 核心数据结构

```rust
pub struct EwcLifelong {
    // 可学习参数：8 输入 × 4 输出 = 32 个权重
    params: [f32; N_PARAMS],          // 当前参数 θ
    
    // Fisher 信息
    fisher: [f32; N_PARAMS],          // 参数重要性 F
    
    // 先前任务快照
    theta_star: [f32; N_PARAMS],      // θ*
    
    // 梯度累积
    grad_accum: [f32; N_PARAMS],      // 梯度平方累积
    grad_count: u32,                  // 梯度样本数
    
    // 任务管理
    task_count: u8,                   // 已完成任务数
    stable_frames: u32,               // 连续稳定帧计数
    
    // 优化调度
    param_cursor: usize,              // 轮询参数索引
    
    // 状态
    frame_count: u32,
    last_loss: f32,
    last_penalty: f32,
    has_prior: bool,                  // 是否有先前任务
}
```

**内存占用**：32 × 5 个 f32 数组 + 元数据 ≈ 640 bytes

### 2. 网络架构

```
输入 (8D CSI 特征)          输出 (4 区域预测)
    [f0] ──╮
    [f1] ──┼──→ [w00-w07] ──→ [o0]  区域 0
    [f2] ──┼──→ [w10-w17] ──→ [o1]  区域 1
    ...    │
    [f7] ──╯──→ [w30-w37] ──→ [o3]  区域 3
```

**前向传播**：
```rust
fn forward(&self, features: &[f32]) -> [f32; N_OUTPUT] {
    let mut output = [0.0f32; N_OUTPUT];
    for o in 0..N_OUTPUT {
        let base = o * N_INPUT;
        let mut sum = 0.0f32;
        for i in 0..N_INPUT {
            sum += self.params[base + i] * features[i];
        }
        output[o] = sum;
    }
    output
}
```

### 3. 参数初始化

```rust
const fn default_params() -> [f32; N_PARAMS] {
    let mut p = [0.0f32; N_PARAMS];
    let mut i = 0;
    while i < N_PARAMS {
        // 确定性伪随机：交替符号 + 缩放索引
        let sign = if i % 2 == 0 { 1.0 } else { -1.0 };
        let magnitude = (i as f32 * 37.0 + 10.0) / 1000.0 * sign;
        p[i] = magnitude;
        i += 1;
    }
    p
}
```

**设计理由**：
- `const fn`：编译期计算，无运行时开销
- 确定性：无 RNG 依赖，行为可复现
- 对称破坏：交替符号确保梯度流动

### 4. 主处理流程

```rust
pub fn process_frame(&mut self, features: &[f32], target_zone: i32) -> &[(i32, f32)] {
    // 1. 前向传播
    let predicted = self.forward(features);
    
    if target_zone >= 0 {
        let tz = target_zone as usize;
        
        // 2. 计算损失
        let current_loss = self.compute_mse_loss(&predicted, tz);
        let ewc_penalty = if self.has_prior { self.compute_ewc_penalty() } else { 0.0 };
        let total_loss = current_loss + ewc_penalty;
        
        // 3. 估计梯度（有限差分，轮询子集）
        self.update_gradients(features, tz);
        
        // 4. 梯度下降更新
        self.gradient_step(features, tz);
        
        // 5. 稳定性跟踪
        if current_loss < STABLE_LOSS_THRESHOLD {
            self.stable_frames += 1;
        } else {
            self.stable_frames = 0;
        }
        
        // 6. 任务边界检测
        if self.stable_frames >= STABLE_FRAMES_THRESHOLD && self.task_count < MAX_TASKS {
            self.commit_task();
            return &[(EVENT_NEW_TASK_LEARNED, task_count), (EVENT_FISHER_UPDATE, mean_fisher)];
        }
        
        // 7. 定期报告
        if self.frame_count % REPORT_INTERVAL == 0 {
            return &[(EVENT_KNOWLEDGE_RETAINED, ewc_penalty), 
                     (EVENT_FORGETTING_RISK, risk)];
        }
    }
    &[]
}
```

### 5. EWC 惩罚计算

```rust
fn compute_ewc_penalty(&self) -> f32 {
    let mut penalty = 0.0f32;
    for i in 0..N_PARAMS {
        let diff = self.params[i] - self.theta_star[i];
        penalty += self.fisher[i] * diff * diff;
    }
    (LAMBDA / 2.0) * penalty
}
```

### 6. 有限差分梯度估计

```rust
fn update_gradients(&mut self, features: &[f32], target: usize) {
    let predicted = self.forward(features);
    let base_loss = self.compute_mse_loss(&predicted, target);
    
    for _step in 0..PARAMS_PER_FRAME {  // 每帧 4 个参数
        let idx = self.param_cursor;
        self.param_cursor = (self.param_cursor + 1) % N_PARAMS;
        
        // 正向扰动
        self.params[idx] += EPSILON;  // 0.01
        let perturbed_pred = self.forward(features);
        let perturbed_loss = self.compute_mse_loss(&perturbed_pred, target);
        self.params[idx] -= EPSILON;  // 恢复
        
        // 有限差分
        let grad = (perturbed_loss - base_loss) / EPSILON;
        
        // Fisher 估计（梯度平方的 EMA）
        self.grad_accum[idx] = FISHER_ALPHA * grad * grad 
                             + (1.0 - FISHER_ALPHA) * self.grad_accum[idx];
        self.grad_count += 1;
    }
}
```

### 7. 带 EWC 的梯度下降

```rust
fn gradient_step(&mut self, features: &[f32], target: usize) {
    let predicted = self.forward(features);
    
    for o in 0..N_OUTPUT {
        let target_val = if o == target { 1.0 } else { 0.0 };
        let error = predicted[o] - target_val;
        
        let base = o * N_INPUT;
        for i in 0..N_INPUT {
            // MSE 梯度
            let grad_mse = 2.0 * error * features[i] / N_OUTPUT as f32;
            
            // EWC 梯度
            let grad_ewc = if self.has_prior {
                LAMBDA * self.fisher[base + i] 
                    * (self.params[base + i] - self.theta_star[base + i])
            } else { 0.0 };
            
            let total_grad = grad_mse + grad_ewc;
            self.params[base + i] -= LEARNING_RATE * total_grad;  // 0.001
        }
    }
}
```

### 8. 任务提交

```rust
fn commit_task(&mut self) {
    // 1. 快照参数
    self.theta_star = self.params;
    
    // 2. 更新 Fisher
    if self.has_prior {
        // 在线合并：平均新旧 Fisher
        for i in 0..N_PARAMS {
            self.fisher[i] = 0.5 * self.fisher[i] + 0.5 * self.grad_accum[i];
        }
    } else {
        self.fisher = self.grad_accum;
    }
    
    // 3. 重置
    self.grad_accum = [0.0; N_PARAMS];
    self.grad_count = 0;
    self.stable_frames = 0;
    self.task_count += 1;
    self.has_prior = true;
}
```

---

## 关键代码路径与文件引用

### 调用链

```
调用者 (如 lib.rs 或其他模块)
    ↓
EwcLifelong::process_frame(features, target_zone)
    ├── forward()                    [line 265-276]
    ├── compute_mse_loss()           [line 279-287]
    ├── compute_ewc_penalty()        [line 290-297]
    ├── update_gradients()           [line 300-324]
    ├── gradient_step()              [line 327-352]
    └── commit_task()                [line 355-376]
        └── mean_fisher()            [line 379-385]
```

### 关键常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `N_PARAMS` | 32 | 参数数量（8×4）|
| `N_INPUT` | 8 | 输入维度 |
| `N_OUTPUT` | 4 | 输出维度（区域数）|
| `LAMBDA` | 1000.0 | EWC 正则化强度 |
| `EPSILON` | 0.01 | 有限差分步长 |
| `PARAMS_PER_FRAME` | 4 | 每帧更新参数数 |
| `LEARNING_RATE` | 0.001 | 学习率 |
| `STABLE_FRAMES_THRESHOLD` | 100 | 任务边界帧数（5秒@20Hz）|
| `STABLE_LOSS_THRESHOLD` | 0.1 | 稳定损失阈值 |
| `FISHER_ALPHA` | 0.01 | Fisher EMA 因子 |
| `MAX_TASKS` | 32 | 最大任务数 |
| `REPORT_INTERVAL` | 20 | 报告间隔（1秒@20Hz）|

### 事件 ID

| ID | 名称 | 值含义 |
|-----|------|--------|
| 745 | KNOWLEDGE_RETAINED | EWC 惩罚大小（越小越好）|
| 746 | NEW_TASK_LEARNED | 新任务计数 |
| 747 | FISHER_UPDATE | Fisher 信息均值 |
| 748 | FORGETTING_RISK | 惩罚/损失比率 |

---

## 依赖与外部交互

### 1. 外部 crate

```rust
use libm::fabsf;  // 仅用于测试
```

**注意**：核心实现无外部依赖，仅使用标准数学运算。

### 2. 输入数据

| 输入 | 类型 | 说明 |
|------|------|------|
| `features` | `&[f32]` | 8D CSI 特征向量（子载波组幅度均值）|
| `target_zone` | `i32` | 真实区域标签（0-3），-1 表示无标签 |

### 3. 模块间关系

| 模块 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 父模块 | 模块声明和事件 ID |
| `lrn_meta_adapt.rs` | 可集成 | 元学习可调整 LAMBDA 和学习率 |
| `occupancy.rs` | 潜在调用者 | 区域 occupancy 预测 |

### 4. 与标准 EWC 论文对比

| 方面 | Kirkpatrick et al. 2017 | 本实现 |
|------|------------------------|--------|
| 网络 | 多层神经网络 | 单层线性分类器 |
| 梯度计算 | 反向传播 | 有限差分 |
| Fisher 计算 | 整个数据集 | 在线 EMA |
| 任务边界 | 人工指定 | 自动检测 |
| 参数更新 | 每批次 | 每帧轮询子集 |

---

## 风险、边界与改进建议

### 1. 数值稳定性

**风险点**：
- 有限差分可能受数值精度影响
- Fisher 信息可能累积过大值
- 损失为 0 时遗忘风险计算除零

**缓解措施**：
- 使用 `1e-8` 保护除零
- Fisher EMA 平滑（α=0.01）
- 参数值钳制（隐式通过梯度）

### 2. 性能特征

| 指标 | 值 | 分析 |
|------|-----|------|
| 预算等级 | L (Lightweight) | < 2ms |
| 每帧操作 | 4 次前向 + 1 次梯度 | 约 200 次乘加 |
| 内存占用 | ~640 bytes | 极小 |
| 任务切换延迟 | 5 秒 | 100 帧 @ 20Hz |

### 3. 学习限制

| 限制 | 说明 | 缓解 |
|------|------|------|
| 线性模型 | 仅单层，表达能力有限 | 特征工程预处理 |
| 固定输入维度 | 8D 硬编码 | 确保输入一致性 |
| 有限差分误差 | O(ε) 截断误差 | 使用较小 ε |
| 轮询延迟 | 8 帧更新全部参数 | 可接受用于慢变环境 |

### 4. 灾难性遗忘防护效果

**理论保证**：
- 高 Fisher 参数受强约束
- 低 Fisher 参数可自由调整

**实际考虑**：
- 任务相似度影响：差异大的任务可能仍有干扰
- Fisher 估计质量：样本不足时估计不准
- lambda 调参：过大阻碍学习，过小遗忘严重

### 5. 改进建议

#### 短期
1. **动态 LAMBDA**：根据任务相似度调整正则化强度
2. **早停机制**：损失不再下降时提前结束任务学习
3. **参数重要性可视化**：输出 Fisher 分布用于调试

#### 中期
1. **二阶近似**：使用对角 Hessian 替代 Fisher
2. **经验回放**：存储旧任务样本辅助记忆
3. **稀疏更新**：只更新最重要的参数子集

#### 长期
1. **模块化网络**：不同任务使用不同子网络
2. **生成回放**：学习生成旧任务数据
3. **元学习初始化**：MAML 风格快速适应

### 6. 测试覆盖

| 测试 | 覆盖功能 |
|------|----------|
| `test_const_new` | 常量初始化 |
| `test_default_params_nonzero` | 参数初始化多样性 |
| `test_forward_produces_output` | 前向传播 |
| `test_insufficient_features_no_events` | 输入验证 |
| `test_inference_only_no_learning` | 纯推理模式 |
| `test_learning_reduces_loss` | 学习效果 |
| `test_ewc_penalty_zero_without_prior` | EWC 无先前任务 |
| `test_task_boundary_detection` | 任务边界 |
| `test_fisher_starts_zero` | Fisher 初始化 |
| `test_commit_task_sets_prior` | 任务提交 |
| `test_ewc_penalty_nonzero_after_drift` | EWC 惩罚效果 |
| `test_predict_deterministic` | 确定性预测 |
| `test_reset` | 重置功能 |
| `test_max_tasks_cap` | 最大任务限制 |

### 7. 使用示例

```rust
use wifi_densepose_wasm_edge::lrn_ewc_lifelong::EwcLifelong;

static mut EWC: EwcLifelong = EwcLifelong::new();

fn on_frame(csi_features: &[f32; 8], ground_truth_zone: Option<u8>) {
    let ewc = unsafe { &mut *core::ptr::addr_of_mut!(EWC) };
    
    let target = ground_truth_zone.map(|z| z as i32).unwrap_or(-1);
    let events = ewc.process_frame(csi_features, target);
    
    for (event_id, value) in events {
        emit(event_id, value);
    }
    
    // 获取当前预测
    let predicted_zone = ewc.predict(csi_features);
}
```

---

## 附录：EWC 数学原理

### 贝叶斯视角

EWC 可视为近似贝叶斯推断：

```
log P(θ | D_new, D_old) = log P(D_new | θ) + log P(θ | D_old) - log P(D_new)
```

其中先验 `P(θ | D_old)` 用高斯近似：
```
log P(θ | D_old) ≈ -1/2 * Σ F_i * (θ_i - θ_i*)² + const
```

### Fisher 信息矩阵

Fisher 信息定义为：
```
F_ij = E[(∂log p(x|θ)/∂θ_i)(∂log p(x|θ)/∂θ_j)]
```

对角近似（本实现）：
```
F_ii ≈ E[(∂log p(x|θ)/∂θ_i)²]
```

对于神经网络，这近似于损失函数 Hessian 的对角线。

---

*文档版本: 1.0*
*研究日期: 2026-04-05*
*对应代码版本: wifi-densepose-wasm-edge v0.3.0*
