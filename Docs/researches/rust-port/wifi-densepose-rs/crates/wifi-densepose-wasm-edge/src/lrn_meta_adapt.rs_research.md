# WiFi-DensePose WASM Edge - lrn_meta_adapt.rs 深度研究文档

## 场景与职责

`lrn_meta_adapt.rs` 是元学习（Meta-Learning）参数自优化模块，属于 ADR-041 Category 7 "Adaptive Learning" 子类别。该模块通过爬山算法（Hill-Climbing）动态优化 8 个关键运行时参数，使系统能够根据环境反馈自动调整感知阈值。

### 核心职责
1. **参数自适应优化**：自动调整 8 个感知阈值参数
2. **性能反馈闭环**：基于真阳性/假阳性反馈优化
3. **安全约束保障**：参数边界检查和失败回滚
4. **渐进式探索**：轮询参数空间，避免激进变化

### 应用场景
- **环境自适应**：不同房间自动调整 presence 检测阈值
- **误报抑制**：根据用户反馈降低 false positive
- **性能调优**：无需人工干预的持续参数优化
- **A/B 测试自动化**：自动评估不同参数配置效果

---

## 功能点目的

### 1. 可调整参数集

8 个关键感知参数及其优化范围：

| 索引 | 参数 | 默认值 | 范围 | 步长 | 用途 |
|------|------|--------|------|------|------|
| 0 | presence_threshold | 0.05 | 0.01-0.50 | 0.01 | 人员存在检测阈值 |
| 1 | motion_threshold | 0.10 | 0.02-1.00 | 0.02 | 运动检测阈值 |
| 2 | coherence_threshold | 0.70 | 0.30-0.99 | 0.02 | 信号相干性阈值 |
| 3 | gesture_dtw_threshold | 2.50 | 0.50-5.00 | 0.20 | 手势匹配阈值 |
| 4 | anomaly_energy_ratio | 50.0 | 10.0-200.0 | 5.0 | 异常能量比率 |
| 5 | zone_occupancy_thresh | 0.02 | 0.005-0.10 | 0.005 | 区域 occupancy 阈值 |
| 6 | vital_apnea_seconds | 20.0 | 10.0-60.0 | 2.0 | 呼吸暂停检测秒数 |
| 7 | intrusion_sensitivity | 0.30 | 0.05-0.90 | 0.03 | 入侵检测灵敏度 |

### 2. 性能评分函数

```
score = true_positive_rate - 2 × false_positive_rate
```

**设计原理**：
- 真阳性率（TPR）：正确检测的比例
- 假阳性率（FPR）：误报的比例
- **FPR 惩罚加倍**：避免过度敏感导致的误报泛滥

### 3. 爬山优化算法

**优化循环**（在 `on_timer` 中执行，默认 1Hz）：

```
1. 基线测量（EVAL_WINDOW 个 tick）
   ↓ 记录 baseline_score
2. 扰动当前参数（+/- step_size）
   ↓
3. 评估测量（EVAL_WINDOW 个 tick）
   ↓ 计算 current_score
4. 比较决策
   ├── score > baseline: 保留扰动
   └── score <= baseline: 恢复前值
5. 安全检查
   └── 连续 3 次失败 → 回滚所有参数
6. 切换到下一个参数
```

### 4. 安全回滚机制

**触发条件**：连续 3 次扰动失败（MAX_CONSECUTIVE_FAILURES）

**回滚操作**：
1. 恢复所有参数到上次快照值
2. 重置失败计数
3. 重置轮询索引到 0
4. 发射 ROLLBACK_TRIGGERED 事件

---

## 具体技术实现

### 1. 核心数据结构

```rust
/// 可调参数
struct TunableParam {
    value: f32,         // 当前值
    min_bound: f32,     // 最小边界
    max_bound: f32,     // 最大边界
    step_size: f32,     // 扰动步长
    prev_value: f32,    // 扰动前值（用于恢复）
}

/// 优化阶段
enum OptPhase {
    Baseline,      // 基线测量
    Evaluating,    // 扰动评估
}

pub struct MetaAdapter {
    params: [TunableParam; NUM_PARAMS],           // 8 个参数
    rollback_snapshot: [f32; NUM_PARAMS],         // 回滚快照
    phase: OptPhase,                              // 当前阶段
    current_param: usize,                         // 当前扰动参数索引
    perturb_direction: i8,                        // +1 或 -1
    baseline_score: f32,                          // 基线分数
    current_score: f32,                           // 当前分数
    
    // 反馈累积
    true_positives: u16,
    false_positives: u16,
    total_events: u16,
    
    // 状态
    eval_ticks: u16,                              // 当前评估 tick
    consecutive_failures: u8,                     // 连续失败计数
    iteration_count: u32,                         // 总迭代数
    success_count: u32,                           // 成功次数
    meta_level: u16,                              // 完整轮询次数
    sweep_idx: usize,                             // 轮询内索引
}
```

**内存占用**：约 200 bytes

### 2. 参数初始化

```rust
pub const fn new() -> Self {
    Self {
        params: [
            TunableParam::new(0.05, 0.01, 0.50, 0.01),   // presence_threshold
            TunableParam::new(0.10, 0.02, 1.00, 0.02),   // motion_threshold
            TunableParam::new(0.70, 0.30, 0.99, 0.02),   // coherence_threshold
            TunableParam::new(2.50, 0.50, 5.00, 0.20),   // gesture_dtw_threshold
            TunableParam::new(50.0, 10.0, 200.0, 5.0),   // anomaly_energy_ratio
            TunableParam::new(0.02, 0.005, 0.10, 0.005), // zone_occupancy_thresh
            TunableParam::new(20.0, 10.0, 60.0, 2.0),    // vital_apnea_seconds
            TunableParam::new(0.30, 0.05, 0.90, 0.03),   // intrusion_sensitivity
        ],
        rollback_snapshot: [0.05, 0.10, 0.70, 2.50, 50.0, 0.02, 20.0, 0.30],
        // ... 其他初始化
    }
}
```

### 3. 定时器回调（优化循环）

```rust
pub fn on_timer(&mut self) -> &[(i32, f32)] {
    static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
    let mut n_ev = 0usize;
    
    self.eval_ticks += 1;
    let score = self.compute_score();
    self.current_score = score;
    
    match self.phase {
        OptPhase::Baseline => {
            if self.eval_ticks >= EVAL_WINDOW {  // 10 ticks
                self.baseline_score = score;
                self.apply_perturbation();       // 应用扰动
                self.reset_accumulators();
                self.phase = OptPhase::Evaluating;
            }
        }
        OptPhase::Evaluating => {
            if self.eval_ticks >= EVAL_WINDOW {
                self.iteration_count += 1;
                let improved = score > self.baseline_score;
                
                if improved {
                    // 保留扰动
                    self.consecutive_failures = 0;
                    self.success_count += 1;
                    EVENTS[n_ev] = (EVENT_PARAM_ADJUSTED, param_idx + value/1000);
                    EVENTS[n_ev+1] = (EVENT_ADAPTATION_SCORE, score);
                } else {
                    // 恢复前值
                    self.params[self.current_param].value = 
                        self.params[self.current_param].prev_value;
                    self.consecutive_failures += 1;
                }
                
                // 安全检查
                if self.consecutive_failures >= MAX_CONSECUTIVE_FAILURES {
                    self.safety_rollback();
                    EVENTS[n_ev] = (EVENT_ROLLBACK_TRIGGERED, self.meta_level as f32);
                }
                
                // 推进到下一参数
                self.advance_sweep();
                self.reset_accumulators();
                self.phase = OptPhase::Baseline;
                
                // 周期性报告 meta_level
                if self.sweep_idx == 0 {
                    EVENTS[n_ev] = (EVENT_META_LEVEL, self.meta_level as f32);
                }
            }
        }
    }
    
    unsafe { &EVENTS[..n_ev] }
}
```

### 4. 扰动应用

```rust
fn apply_perturbation(&mut self) {
    let p = &mut self.params[self.current_param];
    p.prev_value = p.value;  // 保存前值
    
    let delta = p.step_size * self.perturb_direction as f32;
    p.value += delta;
    p.clamp();  // 边界钳制
    
    // 交替扰动方向
    self.perturb_direction = if self.perturb_direction > 0 { -1 } else { 1 };
}
```

### 5. 钳制实现

```rust
impl TunableParam {
    fn clamp(&mut self) {
        if self.value < self.min_bound { self.value = self.min_bound; }
        if self.value > self.max_bound { self.value = self.max_bound; }
    }
}
```

### 6. 评分计算

```rust
fn compute_score(&self) -> f32 {
    if self.total_events == 0 { return 0.0; }
    
    let total = self.total_events as f32;
    let tp_rate = self.true_positives as f32 / total;
    let fp_rate = self.false_positives as f32 / total;
    
    tp_rate - 2.0 * fp_rate  // FPR 惩罚加倍
}
```

### 7. 反馈报告接口

```rust
/// 报告真阳性（正确检测）
pub fn report_true_positive(&mut self) {
    self.true_positives = self.true_positives.saturating_add(1);
    self.total_events = self.total_events.saturating_add(1);
}

/// 报告假阳性（误报）
pub fn report_false_positive(&mut self) {
    self.false_positives = self.false_positives.saturating_add(1);
    self.total_events = self.total_events.saturating_add(1);
}

/// 报告普通事件（用于总数归一化）
pub fn report_event(&mut self) {
    self.total_events = self.total_events.saturating_add(1);
}
```

### 8. 安全回滚

```rust
fn safety_rollback(&mut self) {
    for i in 0..NUM_PARAMS {
        self.params[i].value = self.rollback_snapshot[i];
        self.params[i].prev_value = self.rollback_snapshot[i];
    }
    self.consecutive_failures = 0;
    self.sweep_idx = 0;
    self.current_param = 0;
}
```

### 9. 快照更新

```rust
fn advance_sweep(&mut self) {
    self.sweep_idx += 1;
    if self.sweep_idx >= NUM_PARAMS {
        self.sweep_idx = 0;
        self.meta_level = self.meta_level.saturating_add(1);
        self.snapshot_params();  // 成功完成一轮后更新快照
    }
    self.current_param = self.sweep_idx;
}

fn snapshot_params(&mut self) {
    for i in 0..NUM_PARAMS {
        self.rollback_snapshot[i] = self.params[i].value;
    }
}
```

---

## 关键代码路径与文件引用

### 调用链

```
调用者（如 lib.rs::on_timer）
    ↓
MetaAdapter::on_timer()
    ├── compute_score()              [line 277-285]
    ├── apply_perturbation()         [line 288-298]
    ├── advance_sweep()              [line 301-310]
    ├── reset_accumulators()         [line 313-318]
    ├── snapshot_params()            [line 321-325]
    └── safety_rollback()            [line 328-337]

外部反馈（检测模块）
    ↓
MetaAdapter::report_true_positive()
MetaAdapter::report_false_positive()
MetaAdapter::report_event()
```

### 关键常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `NUM_PARAMS` | 8 | 可调参数数量 |
| `MAX_CONSECUTIVE_FAILURES` | 3 | 最大连续失败次数 |
| `EVAL_WINDOW` | 10 | 评估窗口（tick 数）|
| `DEFAULT_STEP_FRAC` | 0.05 | 默认步长比例 |

### 事件 ID

| ID | 名称 | 触发条件 | 值编码 |
|-----|------|----------|--------|
| 740 | PARAM_ADJUSTED | 参数优化成功 | 索引 + 值/1000 |
| 741 | ADAPTATION_SCORE | 适应评分 | 当前分数 |
| 742 | ROLLBACK_TRIGGERED | 安全回滚 | meta_level |
| 743 | META_LEVEL | 优化轮次 | 完整轮询次数 |

---

## 依赖与外部交互

### 1. 外部 crate

无外部依赖，纯 Rust 标准库实现。

### 2. 模块间关系

| 模块 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 父模块 | 模块声明和事件 ID |
| `gesture.rs` | 可调参数消费者 | gesture_dtw_threshold |
| `coherence.rs` | 可调参数消费者 | coherence_threshold |
| `adversarial.rs` | 可调参数消费者 | anomaly_energy_ratio |
| `occupancy.rs` | 可调参数消费者 | zone_occupancy_thresh |
| `intrusion.rs` | 可调参数消费者 | intrusion_sensitivity |
| `vital_trend.rs` | 可调参数消费者 | vital_apnea_seconds |
| `presence` 检测 | 可调参数消费者 | presence_threshold, motion_threshold |

### 3. 反馈来源

元学习模块本身不直接感知环境，依赖其他模块报告反馈：

```rust
// 在 gesture.rs 中
if gesture_detected && user_confirmed {  // 真阳性
    meta_adapter.report_true_positive();
} else if false_alarm {  // 假阳性
    meta_adapter.report_false_positive();
}
```

---

## 风险、边界与改进建议

### 1. 优化算法限制

| 限制 | 说明 | 影响 |
|------|------|------|
| 爬山算法 | 仅局部搜索 | 可能陷入局部最优 |
| 单参数扰动 | 不考虑参数交互 | 错过协同效应 |
| 固定步长 | 无法自适应调整 | 精细/粗糙搜索权衡 |
| 二元反馈 | 仅 TP/FP，无置信度 | 信息损失 |

### 2. 反馈质量依赖

**风险**：
- 反馈延迟：用户确认可能有延迟
- 反馈稀疏：某些场景反馈很少
- 反馈噪声：用户可能误判

**缓解**：
- 使用 `saturating_add` 防止溢出
- EVAL_WINDOW 累积平滑噪声
- 回滚机制防止灾难性参数漂移

### 3. 性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 预算等级 | S (Standard) | < 5ms |
| 调用频率 | 1 Hz | 定时器驱动 |
| 优化周期 | 80 秒 | 8 参数 × 10 秒评估 |
| 内存占用 | ~200 bytes | 极小 |

### 4. 参数耦合问题

**问题**：参数间可能存在依赖关系
- 降低 `motion_threshold` 可能增加 presence 误报
- 调整 `coherence_threshold` 影响所有检测模块

**当前方案**：
- 独立优化每个参数
- 依赖安全回滚处理负面交互

**改进方向**：
- 协方差感知优化
- 参数分组策略

### 5. 改进建议

#### 短期
1. **自适应步长**：根据改进幅度动态调整 step_size
2. **参数优先级**：根据重要性排序优化顺序
3. **反馈权重**：根据置信度加权 TP/FP

#### 中期
1. **贝叶斯优化**：使用高斯过程建模参数-性能关系
2. **多目标优化**：同时优化多个指标（延迟、准确率、能耗）
3. **A/B 测试框架**：并行评估多组参数

#### 长期
1. **强化学习**：将参数优化建模为 MDP
2. **迁移元学习**：跨设备共享优化经验
3. **因果推断**：识别参数变化的因果效应

### 6. 测试覆盖

| 测试 | 覆盖功能 |
|------|----------|
| `test_new_state` | 初始化状态 |
| `test_default_params` | 默认参数值 |
| `test_score_computation` | 评分计算 |
| `test_score_all_false_positives` | 极端评分 |
| `test_score_empty` | 空反馈处理 |
| `test_param_clamping` | 边界钳制 |
| `test_optimization_cycle` | 完整优化周期 |
| `test_safety_rollback` | 安全回滚 |
| `test_full_sweep_increments_meta_level` | 轮询推进 |

**测试缺口**：
- 多参数交互场景
- 边界条件（最小/最大边界）
- 长时间运行稳定性

### 7. 集成示例

```rust
use wifi_densepose_wasm_edge::lrn_meta_adapt::MetaAdapter;

static mut META: MetaAdapter = MetaAdapter::new();

// 在定时器回调中
fn on_timer() {
    let meta = unsafe { &mut *core::ptr::addr_of_mut!(META) };
    let events = meta.on_timer();
    
    for (event_id, value) in events {
        emit(event_id, value);
    }
}

// 在检测模块中报告反馈
fn on_gesture_detected(confirmed: bool) {
    let meta = unsafe { &mut *core::ptr::addr_of_mut!(META) };
    
    if confirmed {
        meta.report_true_positive();
    } else {
        meta.report_false_positive();
    }
}

// 获取当前优化后的参数
fn get_optimized_threshold(param_idx: usize) -> f32 {
    let meta = unsafe { &*core::ptr::addr_of!(META) };
    meta.get_param(param_idx)
}
```

### 8. 与其他学习模块协作

```
┌─────────────────────────────────────────────────────────┐
│                    学习模块协作架构                       │
├─────────────────────────────────────────────────────────┤
│  lrn_meta_adapt.rs                                      │
│  ├── 调整 gesture_dtw_threshold ──→ lrn_dtw_gesture_learn.rs│
│  ├── 调整 presence_threshold ────→  presence 检测模块    │
│  └── 调整 anomaly_energy_ratio ──→ lrn_anomaly_attractor.rs│
│                                                         │
│  lrn_ewc_lifelong.rs                                    │
│  └── 多任务学习（不受 meta_adapt 直接影响）              │
│                                                         │
│  反馈流：                                               │
│  检测模块 ──TP/FP──→ lrn_meta_adapt ──参数调整──→ 检测模块│
└─────────────────────────────────────────────────────────┘
```

---

## 附录：元学习概念

### 元学习（Learning to Learn）

传统机器学习：从数据学习模型参数
元学习：从学习任务学习优化策略

本模块的元学习层次：
1. **基础层**：各检测模块学习特定任务
2. **元层**：本模块学习如何调整参数以优化性能

### 爬山算法变体

本实现使用**随机爬山**（Stochastic Hill Climbing）：
- 随机选择扰动方向（+/-）
- 接受任何改进（不仅仅是最大改进）

替代方案：
- **最陡上升**：尝试所有方向，选择最佳
- **模拟退火**：偶尔接受劣化解以逃离局部最优

---

*文档版本: 1.0*
*研究日期: 2026-04-05*
*对应代码版本: wifi-densepose-wasm-edge v0.3.0*
