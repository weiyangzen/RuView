# WiFi-DensePose WASM Edge - lrn_dtw_gesture_learn.rs 深度研究文档

## 场景与职责

`lrn_dtw_gesture_learn.rs` 是用户可教学的手势识别模块，属于 ADR-041 Category 7 "Adaptive Learning" 子类别。该模块允许终端用户通过执行手势三次来教授系统新的手势模式，实现真正的个性化手势识别。

### 核心职责
1. **用户教学协议**：实现"静止-动作-静止"的学习状态机
2. **DTW 模板学习**：通过动态时间规整（Dynamic Time Warping）比较和平均多次演练
3. **实时手势识别**：将输入轨迹与存储模板匹配，识别已学习手势
4. **模板管理**：支持最多 16 个手势模板的存储和检索

### 应用场景
- **智能家居控制**：用户自定义手势控制灯光、空调
- **无障碍交互**：为特殊需求用户定制手势命令
- **工业控制**：操作员定义特定手势控制设备
- **安全认证**：基于个人手势模式的生物识别

---

## 功能点目的

### 1. 学习协议设计

**教学流程**（3 次演练学习一个手势）：

```
静止 3秒 (motion < 0.05) 
    ↓
进入 WaitingStill 状态
    ↓
检测到动作开始 (motion >= 0.05)
    ↓
进入 Recording 状态，记录相位变化轨迹
    ↓
检测到动作结束 (motion < 0.05)
    ↓
进入 Captured 状态，保存演练
    ↓
重复上述流程 3 次
    ↓
检查 3 次演练的相似性（DTW 距离 < 3.0）
    ↓
平均 3 次演练 → 创建模板
```

### 2. DTW 距离度量

**动态时间规整**（Dynamic Time Warping）允许时间轴弹性对齐：

```
DTW[i][j] = |a[i] - b[j]| + min(DTW[i-1][j], DTW[i][j-1], DTW[i-1][j-1])
```

**Sakoe-Chiba 带宽约束**：
- 限制 warping 路径偏离对角线的距离
- `BAND_WIDTH = 8`，减少计算量，避免过度扭曲

**归一化**：
- 距离除以路径长度 `(n + m)`
- 使不同长度序列的距离可比较

### 3. 模板存储结构

```rust
struct Template {
    samples: [f32; TEMPLATE_LEN],  // 64 个相位变化样本
    len: usize,                     // 实际长度
    id: u8,                         // 手势 ID（从 100 开始）
}
```

**设计决策**：
- 使用相位变化（delta）而非绝对相位：消除初始相位偏移影响
- 固定长度数组 `TEMPLATE_LEN = 64`：约 3 秒 @ 20Hz
- ID 从 100 开始：避免与预定义手势（1-4）冲突

### 4. 识别状态机

```rust
enum LearnPhase {
    Idle,           // 等待静止
    WaitingStill,   // 已满足静止条件，等待动作
    Recording,      // 正在记录动作
    Captured,       // 动作已捕获，处理中
}
```

---

## 具体技术实现

### 1. 核心数据结构

```rust
pub struct GestureLearner {
    // 存储的模板
    templates: [Template; MAX_TEMPLATES],  // 16 个模板
    template_count: usize,

    // 学习状态
    learn_phase: LearnPhase,
    still_count: u16,                      // 连续静止帧计数
    rehearsals: [[f32; TEMPLATE_LEN]; 3],  // 3 次演练缓冲区
    rehearsal_lens: [usize; 3],
    rehearsal_count: usize,
    recording: [f32; TEMPLATE_LEN],        // 当前录制缓冲区
    recording_len: usize,

    // 识别状态
    window: [f32; TEMPLATE_LEN],           // 滑动窗口（环形缓冲区）
    window_len: usize,
    window_idx: usize,
    prev_phase: f32,
    phase_initialized: bool,
    cooldown: u16,                         // 匹配冷却

    next_id: u8,                           // 下一个模板 ID
}
```

**内存占用估算**：
- templates: 16 × (64 × 4 + 4 + 1) ≈ 4.2KB
- rehearsals: 3 × 64 × 4 = 768B
- recording: 64 × 4 = 256B
- window: 64 × 4 = 256B
- **总计约 5.5KB**

### 2. 学习状态机实现

```rust
match self.learn_phase {
    LearnPhase::Idle => {
        if is_still {
            self.still_count += 1;
            if self.still_count >= STILLNESS_FRAMES {  // 60 帧 @ 20Hz = 3秒
                self.learn_phase = LearnPhase::WaitingStill;
                self.rehearsal_count = 0;
            }
        } else {
            self.still_count = 0;
        }
    }
    LearnPhase::WaitingStill => {
        if !is_still {
            self.learn_phase = LearnPhase::Recording;
            self.recording_len = 0;
            self.recording[0] = delta;
            self.recording_len = 1;
        }
    }
    LearnPhase::Recording => {
        if self.recording_len < TEMPLATE_LEN {
            self.recording[self.recording_len] = delta;
            self.recording_len += 1;
        }
        if is_still {
            self.learn_phase = LearnPhase::Captured;
        }
    }
    LearnPhase::Captured => {
        // 保存演练并检查是否完成学习
        // ...
    }
}
```

### 3. 演练相似性检查

```rust
fn rehearsals_are_similar(&self) -> bool {
    for i in 0..self.rehearsal_count {
        for j in (i + 1)..self.rehearsal_count {
            let len_i = self.rehearsal_lens[i];
            let len_j = self.rehearsal_lens[j];
            if len_i < 4 || len_j < 4 { return false; }
            
            let dist = dtw_distance(
                &self.rehearsals[i][..len_i],
                &self.rehearsals[j][..len_j],
            );
            if dist >= LEARN_DTW_THRESHOLD {  // 3.0
                return false;
            }
        }
    }
    true
}
```

**配对比较**：3 次演练需要 3 次配对比较（0-1, 0-2, 1-2）

### 4. 模板提交算法

```rust
fn commit_template(&mut self) -> Option<u8> {
    if self.template_count >= MAX_TEMPLATES { return None; }

    // 找到最大长度
    let mut max_len = 0usize;
    for i in 0..self.rehearsal_count {
        if self.rehearsal_lens[i] > max_len {
            max_len = self.rehearsal_lens[i];
        }
    }
    if max_len < 4 { return None; }

    // 样本级平均
    let mut avg = [0.0f32; TEMPLATE_LEN];
    for s in 0..max_len {
        let mut sum = 0.0f32;
        let mut count = 0u8;
        for r in 0..self.rehearsal_count {
            if s < self.rehearsal_lens[r] {
                sum += self.rehearsals[r][s];
                count += 1;
            }
        }
        if count > 0 { avg[s] = sum / count as f32; }
    }

    let id = self.next_id;
    self.next_id = self.next_id.wrapping_add(1);

    self.templates[self.template_count] = Template {
        samples: avg,
        len: max_len,
        id,
    };
    self.template_count += 1;

    Some(id)
}
```

### 5. DTW 算法实现

```rust
fn dtw_distance(a: &[f32], b: &[f32]) -> f32 {
    let n = a.len();
    let m = b.len();
    if n == 0 || m == 0 { return f32::MAX; }

    // 栈分配代价矩阵：64×64 = 4096 个 f32 ≈ 16KB
    let mut cost = [[f32::MAX; TEMPLATE_LEN]; TEMPLATE_LEN];
    cost[0][0] = fabsf(a[0] - b[0]);

    for i in 0..n {
        for j in 0..m {
            let diff = if i > j { i - j } else { j - i };
            if diff > BAND_WIDTH { continue; }  // Sakoe-Chiba 约束

            let c = fabsf(a[i] - b[j]);

            if i == 0 && j == 0 {
                cost[i][j] = c;
            } else {
                let mut min_prev = f32::MAX;
                if i > 0 && cost[i - 1][j] < min_prev { min_prev = cost[i - 1][j]; }
                if j > 0 && cost[i][j - 1] < min_prev { min_prev = cost[i][j - 1]; }
                if i > 0 && j > 0 && cost[i - 1][j - 1] < min_prev {
                    min_prev = cost[i - 1][j - 1];
                }
                cost[i][j] = c + min_prev;
            }
        }
    }

    let path_len = (n + m) as f32;
    cost[n - 1][m - 1] / path_len
}
```

**时间复杂度**: O(n × m)，带带宽约束后实际为 O(n × BAND_WIDTH)

### 6. 识别逻辑

```rust
// 仅在 Idle 状态且冷却结束时识别
if self.learn_phase == LearnPhase::Idle && self.cooldown == 0
    && self.template_count > 0 && self.window_len >= 8
{
    // 从环形缓冲区构建连续观测
    let mut obs = [0.0f32; TEMPLATE_LEN];
    for i in 0..self.window_len {
        let ri = (self.window_idx + TEMPLATE_LEN - self.window_len + i) % TEMPLATE_LEN;
        obs[i] = self.window[ri];
    }

    let mut best_dist = RECOGNIZE_DTW_THRESHOLD;  // 2.5
    let mut best_id: Option<u8> = None;

    for t in 0..self.template_count {
        let tmpl = &self.templates[t];
        if tmpl.len == 0 || self.window_len < tmpl.len { continue; }

        // 使用观测尾部匹配模板长度
        let start = if self.window_len > tmpl.len + 8 {
            self.window_len - tmpl.len - 8
        } else { 0 };
        let dist = dtw_distance(&obs[start..self.window_len], &tmpl.samples[..tmpl.len]);
        
        if dist < best_dist {
            best_dist = dist;
            best_id = Some(tmpl.id);
        }
    }

    if let Some(id) = best_id {
        self.cooldown = MATCH_COOLDOWN;  // 40 帧 @ 20Hz = 2秒
        return &[(EVENT_GESTURE_MATCHED, id as f32), (EVENT_MATCH_DISTANCE, best_dist)];
    }
}
```

---

## 关键代码路径与文件引用

### 调用链

```
lib.rs 或其他调用者
    ↓
GestureLearner::process_frame(phases, motion_energy)
    ├── 相位变化计算
    ├── 学习状态机处理
    │   ├── Idle → WaitingStill (静止检测)
    │   ├── WaitingStill → Recording (动作开始)
    │   ├── Recording → Captured (动作结束)
    │   └── Captured → 演练保存/模板提交
    │       ├── rehearsals_are_similar()
    │       └── commit_template()
    └── 识别（仅在 Idle 状态）
        └── dtw_distance() 比较所有模板
```

### 关键常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `TEMPLATE_LEN` | 64 | 最大模板长度（约 3 秒 @ 20Hz）|
| `MAX_TEMPLATES` | 16 | 最大存储模板数 |
| `REHEARSALS_REQUIRED` | 3 | 学习所需演练次数 |
| `STILLNESS_THRESHOLD` | 0.05 | 静止判定阈值 |
| `STILLNESS_FRAMES` | 60 | 静止确认帧数（3 秒）|
| `LEARN_DTW_THRESHOLD` | 3.0 | 学习时演练相似度阈值 |
| `RECOGNIZE_DTW_THRESHOLD` | 2.5 | 识别匹配阈值 |
| `MATCH_COOLDOWN` | 40 | 匹配冷却帧数（2 秒）|
| `BAND_WIDTH` | 8 | DTW Sakoe-Chiba 带宽 |

### 事件 ID

| ID | 名称 | 触发条件 |
|-----|------|----------|
| 730 | GESTURE_LEARNED | 成功学习新手势 |
| 731 | GESTURE_MATCHED | 识别到已学习手势 |
| 732 | LRN_MATCH_DISTANCE | 最佳匹配距离 |
| 733 | TEMPLATE_COUNT | 当前模板数量 |

---

## 依赖与外部交互

### 1. 外部 crate

```rust
use libm::fabsf;  // no_std 绝对值函数
```

### 2. Host 数据依赖

| 输入 | 来源 | 用途 |
|------|------|------|
| `phases[0]` | `csi_get_phase(0)` | 主相位变化计算 |
| `motion_energy` | `csi_get_motion_energy()` | 静止/动作判定 |

### 3. 模块间关系

| 模块 | 关系 | 说明 |
|------|------|------|
| `gesture.rs` | 功能互补 | 预定义模板 vs 用户学习模板 |
| `lrn_meta_adapt.rs` | 可集成 | 元学习可调整 DTW 阈值 |
| `lib.rs` | 父模块 | 模块声明和事件 ID 定义 |

### 4. 与 gesture.rs 对比

| 特性 | gesture.rs | lrn_dtw_gesture_learn.rs |
|------|------------|-------------------------|
| 模板来源 | 预定义（4 个） | 用户学习（最多 16 个）|
| 学习方式 | 无 | 3 次演练教学 |
| 模板长度 | 最大 40 | 最大 64 |
| ID 范围 | 1-4 | 100+ |
| 冷却时间 | 40 帧 | 40 帧 |
| DTW 带宽 | 5 | 8 |

---

## 风险、边界与改进建议

### 1. 性能边界

| 指标 | 值 | 分析 |
|------|-----|------|
| 预算等级 | H (Heavy) | < 10ms |
| DTW 复杂度 | O(n×m) | 64×64 = 4096 操作 |
| 最坏情况 | 16 模板 × 4096 = 65536 操作 | 约 0.1ms @ 100MHz |
| 栈使用 | 16KB | DTW 代价矩阵 |

**风险**：连续快速手势可能导致识别延迟。

### 2. 学习失败场景

| 场景 | 原因 | 解决方案 |
|------|------|----------|
| 演练不一致 | 用户动作差异大 | 放宽 LEARN_DTW_THRESHOLD |
| 学习超时 | 动作过长 | 增加 TEMPLATE_LEN |
| 模板满 | 已达 MAX_TEMPLATES | 实现 LRU 替换策略 |
| 相位漂移 | 环境变化 | 使用相对变化而非绝对值 |

### 3. 识别错误模式

| 错误类型 | 原因 | 缓解措施 |
|----------|------|----------|
| 误报 | 相似动作触发 | 提高 RECOGNIZE_DTW_THRESHOLD |
| 漏报 | 动作变化大 | 降低阈值或使用更多模板 |
| 重复触发 | 冷却不足 | 增加 MATCH_COOLDOWN |

### 4. 数值稳定性

- `fabsf` 使用 `libm` 实现，确保 no_std 兼容
- DTW 代价矩阵初始化为 `f32::MAX`，避免未初始化使用
- 空序列返回 `f32::MAX` 表示无效距离

### 5. 改进建议

#### 短期
1. **模板删除功能**：当前无删除已学习手势的接口
2. **学习进度事件**：发射演练计数进度
3. **模板持久化**：WASM 内存重启后模板丢失

#### 中期
1. **自适应阈值**：根据用户习惯调整 DTW 阈值
2. **多子载波融合**：当前仅使用 phases[0]
3. **手势置信度**：基于距离分布计算置信度

#### 长期
1. **在线学习**：运行时持续优化模板
2. **手势分割**：自动检测手势边界，无需静止触发
3. **迁移学习**：预训练模型 + 少量用户微调

### 6. 测试覆盖

| 测试 | 覆盖功能 |
|------|----------|
| `test_new_state` | 初始化状态 |
| `test_dtw_identical` | DTW 相同序列 |
| `test_dtw_different` | DTW 不同序列 |
| `test_dtw_empty` | 空输入处理 |
| `test_learning_protocol` | 完整学习流程 |
| `test_template_capacity` | 模板容量限制 |

**测试缺口**：
- 多模板识别优先级
- 冷却期行为
- 边界值（最小长度 4）

### 7. 集成示例

```rust
use wifi_densepose_wasm_edge::lrn_dtw_gesture_learn::GestureLearner;

static mut LEARNER: GestureLearner = GestureLearner::new();

fn on_frame(phases: &[f32], motion: f32) {
    let learner = unsafe { &mut *core::ptr::addr_of_mut!(LEARNER) };
    let events = learner.process_frame(phases, motion);
    
    for (event_id, value) in events {
        match event_id {
            730 => log_msg("Gesture learned!"),
            731 => log_msg("Gesture matched!"),
            _ => {}
        }
        emit(event_id, value);
    }
}
```

---

## 附录：DTW 算法详解

### 标准 DTW

给定两个序列 A（长度 n）和 B（长度 m），DTW 找到最优对齐路径：

```
D[i][j] = |A[i] - B[j]| + min(D[i-1][j], D[i][j-1], D[i-1][j-1])
```

路径约束：
- 单调性：i 和 j 只增不减
- 连续性：步长为 0 或 1
- 边界：从 (0,0) 到 (n-1,m-1)

### Sakoe-Chiba 带宽

限制路径偏离对角线的距离：
```
|i - j| <= BAND_WIDTH
```

作用：
- 减少计算量：O(n×m) → O(n×BAND_WIDTH)
- 防止过度扭曲：保持时间顺序
- 提高鲁棒性：避免异常对齐

---

*文档版本: 1.0*
*研究日期: 2026-04-05*
*对应代码版本: wifi-densepose-wasm-edge v0.3.0*
