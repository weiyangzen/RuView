# tmp_temporal_logic_guard.rs 深度研究文档

## 场景与职责

`tmp_temporal_logic_guard.rs` 是 WiFi-DensePose WASM Edge 模块中 **Temporal Analysis（时序分析）** 类别的核心组件，实现了基于 LTL（Linear Temporal Logic，线性时序逻辑）的安全不变量检查器。该模块遵循 ADR-041 架构设计，专为 ESP32-S3 等边缘设备的 WASM 运行时环境优化。

### 核心职责
1. **安全规则监控**：实时监控 8 条安全规则的满足情况
2. **时序约束检查**：支持 G（全局）和 F（最终）两类 LTL 算子
3. **违规检测与报告**：检测规则违反并输出反例帧索引
4. **状态机管理**：每条规则维护独立的状态机（Satisfied/Violated/Pending）

### 应用场景
- 医疗监护安全约束（心率、呼吸异常）
- 安防系统逻辑一致性检查
- 跌倒检测与人员存在一致性验证
- 多条件复合安全规则监控

---

## 功能点目的

### 1. LTL 规则分类

#### G-规则（Globally，全局始终）
- **语义**：规则必须在每一帧都满足
- **违规条件**：任一帧违反即触发违规
- **规则列表**：
  - Rule 0: `!fall_alert || presence > 0`（无人员时不能有跌倒告警）
  - Rule 1: `!intrusion_alert || presence > 0`（无人员时不能有入侵告警）
  - Rule 2: `!person_id_active || n_persons > 0`（无人员时不能有人员识别）
  - Rule 3: `!vital_signs_active || coherence >= 0.3`（低相干时不能监测生命体征）
  - Rule 6: `heartrate_bpm <= 150`（心率不超过 150）

#### F-规则（Eventually，最终）
- **语义**：条件触发后必须在截止时间前解除
- **违规条件**：条件持续超过截止时间
- **规则列表**：
  - Rule 4: `motion_start -> motion_end within 300s`（运动开始后 300 秒内必须停止）
  - Rule 5: `breathing > 40 -> alert within 5s`（呼吸过快 5 秒内必须告警）
  - Rule 7: `seizure -> !normal_gait within 60s`（癫痫后 60 秒内必须步态异常）

### 2. 规则状态机

| 状态 | 含义 | 转换条件 |
|------|------|----------|
| Satisfied | 规则满足 | 初始状态；违规条件解除后恢复 |
| Pending | 等待中 | F-规则条件触发，等待截止时间 |
| Violated | 规则违反 | G-规则条件触发 或 F-规则超时 |

### 3. 事件输出系统
| Event ID | 名称 | 含义 |
|---------|------|------|
| 795 | LTL_VIOLATION | 规则违反事件，值为规则 ID |
| 796 | LTL_SATISFACTION | 满足规则数量（周期性报告） |
| 797 | COUNTEREXAMPLE | 违规发生的帧索引 |

---

## 具体技术实现

### 关键数据结构

```rust
// 帧输入数据
#[derive(Clone, Copy)]
pub struct FrameInput {
    pub presence: i32,
    pub n_persons: i32,
    pub motion_energy: f32,
    pub coherence: f32,
    pub breathing_bpm: f32,
    pub heartrate_bpm: f32,
    pub fall_alert: bool,
    pub intrusion_alert: bool,
    pub person_id_active: bool,
    pub vital_signs_active: bool,
    pub seizure_detected: bool,
    pub normal_gait: bool,
}

// 规则状态枚举
#[derive(Clone, Copy, Debug, PartialEq)]
#[repr(u8)]
pub enum RuleState {
    Satisfied = 0,
    Violated = 1,
    Pending = 2,
}

// 规则条目
#[derive(Clone, Copy)]
struct Rule {
    state: RuleState,
    deadline: u32,      // F-规则截止时间
    vio_frame: u32,     // 违规发生帧
}

// LTL 守卫
pub struct TemporalLogicGuard {
    rules: [Rule; NUM_RULES],           // 8 条规则
    vio_counts: [u32; NUM_RULES],       // 违规计数
    frame_idx: u32,                     // 当前帧索引
    report_interval: u32,               // 报告间隔（默认 200 帧）
}
```

### 核心算法

#### 1. 帧处理主流程
```rust
pub fn on_frame(&mut self, input: &FrameInput) -> &[(i32, f32)] {
    self.frame_idx += 1;
    let mut n = 0usize;
    
    // ── G-规则检查（0-3, 6）────────────────────────
    let checks: [(usize, bool); 5] = [
        (0, input.presence == 0 && input.fall_alert),
        (1, input.intrusion_alert && input.presence == 0),
        (2, input.n_persons == 0 && input.person_id_active),
        (3, input.coherence < 0.3 && input.vital_signs_active),
        (6, input.heartrate_bpm > 150.0),
    ];
    
    for (rid, viol) in checks {
        if viol {
            if self.rules[rid].state != RuleState::Violated {
                // 新违规
                self.rules[rid].state = RuleState::Violated;
                self.rules[rid].vio_frame = self.frame_idx;
                self.vio_counts[rid] += 1;
                emit(LTL_VIOLATION, rid as f32);
                emit(COUNTEREXAMPLE, self.frame_idx as f32);
            }
        } else {
            // 违规解除
            self.rules[rid].state = RuleState::Satisfied;
        }
    }
    
    // ── Rule 4: F(motion_start -> motion_end within 300s) ──
    if self.check_deadline_rule(4, input.motion_energy > 0.1, MOTION_STOP_DEADLINE) {
        emit(LTL_VIOLATION, 4.0);
        emit(COUNTEREXAMPLE, self.frame_idx as f32);
    }
    
    // ── Rule 5: G(breathing>40 -> alert within 5s) ──
    if self.check_deadline_rule(5, input.breathing_bpm > 40.0, FAST_BREATH_DEADLINE) {
        emit(LTL_VIOLATION, 5.0);
        emit(COUNTEREXAMPLE, self.frame_idx as f32);
    }
    
    // ── Rule 7: G(seizure -> !normal_gait within 60s) ──
    self.check_seizure_rule(&input, &mut n);
    
    // ── 周期性报告 ──
    if self.frame_idx % self.report_interval == 0 {
        emit(LTL_SATISFACTION, self.satisfied_count() as f32);
    }
    
    &EV[..n]
}
```

#### 2. 通用截止时间规则检查
```rust
fn check_deadline_rule(&mut self, rid: usize, cond: bool, deadline: u32) -> bool {
    match self.rules[rid].state {
        RuleState::Satisfied => {
            if cond {
                // 条件触发，进入 Pending
                self.rules[rid].state = RuleState::Pending;
                self.rules[rid].deadline = self.frame_idx + deadline;
            }
            false
        }
        RuleState::Pending => {
            if !cond {
                // 条件解除，恢复 Satisfied
                self.rules[rid].state = RuleState::Satisfied;
                false
            } else if self.frame_idx >= self.rules[rid].deadline {
                // 超时，触发违规
                self.rules[rid].state = RuleState::Violated;
                self.rules[rid].vio_frame = self.frame_idx;
                self.vio_counts[rid] += 1;
                true
            } else {
                false
            }
        }
        RuleState::Violated => {
            if !cond {
                self.rules[rid].state = RuleState::Satisfied;
            }
            false
        }
    }
}
```

#### 3. 癫痫规则特殊处理（Rule 7）
```rust
// Rule 7: G(seizure -> !normal_gait within 60s)
// 特殊之处：癫痫后 60 秒内出现正常步态才是违规
match self.rules[7].state {
    RuleState::Satisfied => {
        if input.seizure_detected {
            self.rules[7].state = RuleState::Pending;
            self.rules[7].deadline = self.frame_idx + SEIZURE_EXCLUSION;  // 1200 帧
        }
    }
    RuleState::Pending => {
        if input.normal_gait {
            // 在窗口内出现正常步态 → 违规
            self.rules[7].state = RuleState::Violated;
            self.rules[7].vio_frame = self.frame_idx;
            self.vio_counts[7] += 1;
            emit(LTL_VIOLATION, 7.0);
            emit(COUNTEREXAMPLE, self.frame_idx as f32);
        } else if self.frame_idx >= self.rules[7].deadline {
            // 窗口结束未出现正常步态 → 满足
            self.rules[7].state = RuleState::Satisfied;
        }
    }
    RuleState::Violated => {
        if self.frame_idx >= self.rules[7].deadline {
            self.rules[7].state = RuleState::Satisfied;
        }
    }
}
```

---

## 关键代码路径与文件引用

### 本文件关键路径
| 行号 | 函数/结构 | 功能 |
|------|----------|------|
| 9-16 | 常量定义 | 截止时间配置 |
| 18-33 | FrameInput | 帧输入数据结构 |
| 35-40 | RuleState / Rule | 规则状态定义 |
| 42-48 | TemporalLogicGuard | 主结构体 |
| 50-54 | new() | 构造函数 |
| 56-136 | on_frame() | 帧处理主循环 |
| 138-164 | check_deadline_rule() | 通用截止时间检查 |
| 166-179 | 查询方法 | satisfied_count, violation_count 等 |
| 181-285 | 单元测试 | 14 个测试用例 |

### 依赖文件
| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 被调用 | 模块导出，事件类型注册（795-797） |
| `vendor_modules_test.rs` | 测试调用方 | 集成测试（行 725-756） |
| `vendor_modules_bench.rs` | 基准测试调用方 | 性能基准（行 262-272） |

### 调用关系图
```
ESP32 Firmware (WASM3 Runtime)
    │
    ▼
host_get_*()  [FFI Import - 各类传感器数据]
    │
    ▼
FrameInput 构造
    │
    ▼
TemporalLogicGuard::on_frame()  [~20 Hz]
    ├── G-规则检查（即时违规检测）
    ├── F-规则检查（截止时间管理）
    │   └── check_deadline_rule()
    ├── 癫痫规则特殊处理
    └── 周期性状态报告
    │
    ▼
host_emit_event()  [FFI Export]
```

---

## 依赖与外部交互

### 外部依赖
- **无外部 crate 依赖**：纯 Rust 核心实现

### FFI 接口（由宿主提供）
- **输入**：通过 `FrameInput` 结构体传递
  - presence, n_persons: 人员信息
  - motion_energy, coherence: 信号质量
  - breathing_bpm, heartrate_bpm: 生命体征
  - fall_alert, intrusion_alert: 告警状态
  - person_id_active, vital_signs_active: 功能状态
  - seizure_detected, normal_gait: 医疗状态
- **输出**：`csi_emit_event(event_type: i32, value: f32)`

### 模块间交互
- **无向上依赖**：本模块独立运行
- **事件驱动**：通过事件系统与其他模块间接交互
- **典型上游**：医疗检测模块（med_seizure_detect, med_cardiac_arrhythmia 等）

---

## 风险、边界与改进建议

### 已知风险

1. **规则硬编码**
   - 8 条规则在代码中固定
   - 风险：无法适应特定场景的定制需求

2. **截止时间固定**
   - 所有截止时间在编译期确定
   - 风险：不同场景可能需要不同的超时设置

3. **帧率依赖**
   - 截止时间以帧数计算（假设 20Hz）
   - 风险：帧率变化导致实际超时时间偏差

4. **无规则优先级**
   - 所有规则同等处理
   - 风险：关键规则可能被淹没

5. **违规恢复延迟**
   - G-规则违规后需显式条件解除才能恢复
   - 风险：瞬态违规可能持续标记

### 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 帧索引溢出 | u32 循环 | 约 2 年后溢出 |
| 多规则同时违规 | 分别报告 | 每规则独立事件 |
| 重复违规 | 计数累加 | vio_counts 递增 |
| 规则 7 特殊逻辑 | 独立处理 | 与通用 deadline 不同 |
| 事件缓冲区满 | 静默丢弃 | n < 12 检查 |

### 改进建议

1. **可配置规则集**
   ```rust
   // 建议：运行时规则配置
   pub struct RuleConfig {
       pub condition: Box<dyn Fn(&FrameInput) -> bool>,
       pub rule_type: RuleType,  // G or F
       pub deadline_ms: u32,
   }
   ```

2. **规则优先级**
   ```rust
   // 建议：添加优先级字段
   struct Rule {
       state: RuleState,
       deadline: u32,
       vio_frame: u32,
       priority: u8,  // 新增
   }
   ```

3. **时间基准校准**
   ```rust
   // 建议：使用真实时间而非帧计数
   let deadline_timestamp = current_timestamp + deadline_duration;
   ```

4. **违规抑制机制**
   ```rust
   // 建议：相同违规去重
   if vio_frame != last_reported_frame {
       emit(LTL_VIOLATION, ...);
   }
   ```

5. **复合规则支持**
   ```rust
   // 建议：支持 AND/OR 组合
   pub enum CompositeCondition {
       And(Box<Condition>, Box<Condition>),
       Or(Box<Condition>, Box<Condition>),
       Not(Box<Condition>),
       Atom(fn(&FrameInput) -> bool),
   }
   ```

6. **规则模板库**
   - 预定义医疗、安防、工业等场景的规则模板
   - 便于快速部署

### 性能特征

| 指标 | 数值 | 说明 |
|------|------|------|
| 帧处理延迟 | ~5μs | 简单条件判断 |
| 内存占用 | ~128 bytes | 结构体大小 |
| 规则检查复杂度 | O(NUM_RULES) | 固定 8 条规则 |
| 事件输出上限 | 12 事件/帧 | 硬限制 |

---

## 附录：事件 ID 注册表

```rust
// lib.rs 行 499-502
pub const LTL_VIOLATION: i32 = 795;
pub const LTL_SATISFACTION: i32 = 796;
pub const COUNTEREXAMPLE: i32 = 797;
```

## 附录：常量配置

| 常量 | 值 | 说明 |
|------|-----|------|
| NUM_RULES | 8 | 规则总数 |
| FAST_BREATH_DEADLINE | 100 | 呼吸过快告警期限（5s @ 20Hz） |
| SEIZURE_EXCLUSION | 1200 | 癫痫后观察期（60s @ 20Hz） |
| MOTION_STOP_DEADLINE | 6000 | 运动停止期限（300s @ 20Hz） |
| report_interval | 200 | 状态报告间隔（10s @ 20Hz） |

## 附录：规则速查表

| ID | 类型 | 规则描述 | 截止时间 |
|----|------|----------|----------|
| 0 | G | 无人员时不能有跌倒告警 | 即时 |
| 1 | G | 无人员时不能有入侵告警 | 即时 |
| 2 | G | 无人员时不能有人员识别 | 即时 |
| 3 | G | 低相干时不能监测生命体征 | 即时 |
| 4 | F | 运动后 300 秒内必须停止 | 6000 帧 |
| 5 | F | 呼吸过快 5 秒内必须告警 | 100 帧 |
| 6 | G | 心率不超过 150 BPM | 即时 |
| 7 | F | 癫痫后 60 秒内必须步态异常 | 1200 帧 |
