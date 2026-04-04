# aut_psycho_symbolic.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`aut_psycho_symbolic.rs` 是 ADR-041 Autonomous Systems 类别的心理符号推理引擎，实现基于前向链式规则的专家系统。该模块在 ESP32-S3 的 WASM3 解释器上运行，将低层 CSI 特征转换为高层语义结论。

### 1.2 核心职责
- **符号推理**: 基于规则库进行前向链式推理
- **语义解释**: 将 CSI 特征映射为人类可理解的活动描述
- **矛盾检测**: 识别互斥结论的冲突
- **置信度传播**: 计算并传播推理置信度

### 1.3 应用场景
| 场景 | 推理目标 |
|------|----------|
| 智能家居 | "人在休息"、"可能入侵者" |
| 健康监护 | "可能跌倒"、"医疗紧急情况" |
| 安防监控 | "社交活动"、"儿童玩耍" |
| 能源管理 | "离家"、"回家"、"房间空置" |

### 1.4 16 种语义结论
| ID | 结论 | 典型场景 |
|----|------|----------|
| 1 | POSSIBLE_INTRUDER | 夜间高运动 |
| 2 | PERSON_RESTING | 低运动 + 正常呼吸 |
| 3 | PET_OR_ENV | 无存在 + 有运动 |
| 4 | SOCIAL_ACTIVITY | 多人 + 高运动 |
| 5 | EXERCISE | 单人 + 高运动 + 高心率 |
| 6 | POSSIBLE_FALL | 突然静止（前高后低） |
| 7 | INTERFERENCE | 低相干性 + 存在 |
| 8 | SLEEPING | 夜间 + 极低运动 + 呼吸 |
| 9 | COOKING_ACTIVITY | 晚间 + 中度运动 |
| 10 | LEAVING_HOME | 早晨 + 前运动 + 无存在 |
| 11 | ARRIVING_HOME | 晚间 + 存在 onset |
| 12 | CHILD_PLAYING | 多人 + 极高运动 + 白天 |
| 13 | WORKING_DESK | 单人 + 低运动 + 高相干 + 白天 |
| 14 | MEDICAL_DISTRESS | 高心率 + 低运动 |
| 15 | ROOM_EMPTY_STABLE | 无存在 + 无运动 + 高相干 |
| 16 | CROWD_GATHERING | ≥4人 + 高运动 |

---

## 2. 功能点目的

### 2.1 前向链式推理
- **目的**: 从事实（CSI 特征）推导结论
- **机制**: 评估所有规则，触发条件匹配的规则
- **输出**: 最高置信度的结论

### 2.2 置信度传播
- **目的**: 量化推理结果的可靠性
- **机制**: 基础置信度 × 条件匹配质量乘积
- **范围**: [0.0, 1.0]

### 2.3 矛盾检测与解决
- **目的**: 处理互斥结论同时触发的情况
- **机制**: 预定义矛盾对，保留高置信度结论
- **输出**: CONTRADICTION 事件

### 2.4 事件系统
| 事件 ID | 事件名称 | 触发条件 | 值含义 |
|---------|----------|----------|--------|
| 880 | INFERENCE_RESULT | 每帧 | 获胜结论 ID |
| 881 | INFERENCE_CONFIDENCE | 有结论时 | 置信度 [0,1] |
| 882 | RULE_FIRED | 规则触发 | 规则索引 |
| 883 | CONTRADICTION | 矛盾检测 | 编码: a*100 + b |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 比较操作符
```rust
#[derive(Clone, Copy, PartialEq)]
#[repr(u8)]
enum CmpOp {
    Gte = 0,  // Feature >= threshold
    Lt = 1,   // Feature < threshold
    Eq = 2,   // Feature == threshold
    Neq = 3,  // Feature != threshold
}
```

#### 3.1.2 条件结构
```rust
struct Condition {
    feature_id: u8,      // 特征索引 (0-7)
    op: CmpOp,           // 比较操作
    threshold: f32,      // 阈值
}

impl Condition {
    fn evaluate(&self, features: &[f32; NUM_FEATURES]) -> f32 {
        // 返回匹配质量 [0, 1]，0 表示不匹配
    }
}
```

#### 3.1.3 规则结构
```rust
struct Rule {
    conditions: [Condition; CONDS_PER_RULE],  // 4 个条件槽
    conclusion_id: u8,                        // 结论 ID (1-16)
    base_confidence: f32,                     // 基础置信度
}

impl Rule {
    fn evaluate(&self, features: &[f32; NUM_FEATURES]) -> f32 {
        // 返回 0.0（失败）或加权置信度
    }
}
```

#### 3.1.4 推理引擎
```rust
pub struct PsychoSymbolicEngine {
    fired_rules: u16,           // 触发规则位图
    prev_conclusion: u8,        // 上一帧结论
    contradiction_count: u32,   // 矛盾计数
    prev_motion: f32,           // 上一帧运动（用于突变检测）
    frame_count: u32,           // 帧计数
    coherence: f32,             // 外部相干性输入
}
```

### 3.2 8 维特征向量
```rust
const FEAT_PRESENCE: u8 = 0;       // 存在状态 (0/1)
const FEAT_MOTION: u8 = 1;         // 运动能量 [0, ~1000]
const FEAT_BREATHING: u8 = 2;      // 呼吸 BPM
const FEAT_HEARTRATE: u8 = 3;      // 心率 BPM
const FEAT_N_PERSONS: u8 = 4;      // 人数
const FEAT_COHERENCE: u8 = 5;      // 相干性 [0, 1]
const FEAT_TIME_BUCKET: u8 = 6;    // 时段 (0=晨,1=午,2=晚,3=夜)
const FEAT_PREV_MOTION: u8 = 7;    // 前一帧运动
const NUM_FEATURES: usize = 8;
```

### 3.3 16 条规则知识库
```rust
const fn build_knowledge_base() -> [Rule; MAX_RULES] {
    [
        // R0: 存在 + 高运动 + 夜间 → 入侵者
        Rule { 
            conditions: [C(P,Gte,1.0), C(M,Gte,200.0), C(T,Eq,3.0), D],
            conclusion_id: CONCL_POSSIBLE_INTRUDER, 
            base_confidence: 0.80 
        },
        // R1: 存在 + 低运动 + 正常呼吸 → 休息
        Rule { 
            conditions: [C(P,Gte,1.0), C(M,Lt,30.0), C(B,Gte,10.0), C(B,Lt,22.0)],
            conclusion_id: CONCL_PERSON_RESTING, 
            base_confidence: 0.90 
        },
        // R2: 无存在 + 有运动 → 宠物/环境
        Rule { 
            conditions: [C(P,Lt,1.0), C(M,Gte,15.0), D, D],
            conclusion_id: CONCL_PET_OR_ENV, 
            base_confidence: 0.60 
        },
        // ... (共 16 条规则)
    ]
}
```

### 3.4 关键流程

#### 3.4.1 特征构建
```rust
let features: [f32; NUM_FEATURES] = [
    presence,           // 来自 host
    motion,             // 来自 host
    breathing,          // 来自 host
    heartrate,          // 来自 host
    n_persons,          // 来自 host
    self.coherence,     // 外部设置
    time_bucket,        // 来自 host
    self.prev_motion,   // 内部状态
];
```

#### 3.4.2 前向链式推理
```rust
// 评估所有规则
for (i, rule) in KNOWLEDGE_BASE.iter().enumerate() {
    let conf = rule.evaluate(&features);
    if conf > 0.0 {
        self.fired_rules |= 1 << i;
        // 记录触发事件
        // 更新最佳结论
        if conf > best_confidence {
            best_confidence = conf;
            best_conclusion = rule.conclusion_id;
        }
    }
}
```

#### 3.4.3 条件评估
```rust
fn evaluate(&self, features: &[f32; NUM_FEATURES]) -> f32 {
    if self.feature_id == FEAT_DISABLED {
        return 1.0;  // 禁用槽始终通过
    }
    let val = features[self.feature_id as usize];
    match self.op {
        CmpOp::Gte => {
            if val >= self.threshold {
                // 质量 = clamp(val/threshold, 0.5, 1.0)
                let margin = if self.threshold > 1e-6 { val / self.threshold } else { 1.0 };
                clamp(margin, 0.5, 1.0)
            } else { 0.0 }
        }
        CmpOp::Lt => { /* 类似 */ }
        CmpOp::Eq => { /* 差值 < 0.5 */ }
        CmpOp::Neq => { /* 差值 >= 0.5 */ }
    }
}
```

#### 3.4.4 规则评估
```rust
fn evaluate(&self, features: &[f32; NUM_FEATURES]) -> f32 {
    let mut quality_product = 1.0f32;
    for cond in &self.conditions {
        let q = cond.evaluate(features);
        if q == 0.0 { return 0.0; }  // 任一条件失败
        quality_product *= q;
    }
    self.base_confidence * quality_product
}
```

#### 3.4.5 矛盾检测
```rust
const CONTRADICTION_PAIRS: [(u8, u8); 4] = [
    (CONCL_SLEEPING, CONCL_EXERCISE),
    (CONCL_SLEEPING, CONCL_SOCIAL_ACTIVITY),
    (CONCL_ROOM_EMPTY_STABLE, CONCL_POSSIBLE_INTRUDER),
    (CONCL_PERSON_RESTING, CONCL_EXERCISE),
];

for &(a, b) in &CONTRADICTION_PAIRS {
    if fired_conclusions[a as usize] > 0.0 && fired_conclusions[b as usize] > 0.0 {
        // 发送 CONTRADICTION 事件
        // 保留高置信度结论
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── src/
│   ├── aut_psycho_symbolic.rs    # 本模块
│   ├── aut_self_healing_mesh.rs  # 相关自主系统模块
│   ├── lib.rs                     # 模块导出和事件定义
│   └── ...
└── tests/
    └── vendor_modules_test.rs     # 集成测试
```

### 4.2 关键代码路径

#### 4.2.1 初始化路径
```rust
// aut_psycho_symbolic.rs:308-317
pub const fn new() -> Self {
    Self {
        fired_rules: 0,
        prev_conclusion: 0,
        contradiction_count: 0,
        prev_motion: 0.0,
        frame_count: 0,
        coherence: 1.0,
    }
}
```

#### 4.2.2 主处理路径
```rust
// aut_psycho_symbolic.rs:334-430
pub fn process_frame(
    &mut self,
    presence: f32,
    motion: f32,
    breathing: f32,
    heartrate: f32,
    n_persons: f32,
    time_bucket: f32,
) -> &[(i32, f32)]
```

#### 4.2.3 在 lib.rs 中的事件定义
```rust
// lib.rs:538-542
pub const INFERENCE_RESULT: i32 = 880;
pub const INFERENCE_CONFIDENCE: i32 = 881;
pub const RULE_FIRED: i32 = 882;
pub const CONTRADICTION: i32 = 883;
```

### 4.3 测试覆盖
```rust
// aut_psycho_symbolic.rs:472-638
#[cfg(test)]
mod tests {
    #[test]
    fn test_const_constructor() { ... }
    #[test]
    fn test_person_resting() { ... }
    #[test]
    fn test_room_empty() { ... }
    #[test]
    fn test_exercise() { ... }
    #[test]
    fn test_possible_intruder_at_night() { ... }
    #[test]
    fn test_possible_fall() { ... }
    #[test]
    fn test_contradiction_detection() { ... }
    #[test]
    fn test_pet_or_environment() { ... }
    #[test]
    fn test_social_activity() { ... }
    #[test]
    fn test_rule_fired_events() { ... }
    #[test]
    fn test_medical_distress() { ... }
    #[test]
    fn test_interference() { ... }
    #[test]
    fn test_reset() { ... }
}
```

### 4.4 集成测试
```rust
// tests/vendor_modules_test.rs:973-1000
#[test]
fn aut_psycho_symbolic_init() { ... }

#[test]
fn aut_psycho_symbolic_empty_room() { ... }

#[test]
fn aut_psycho_symbolic_fires_rules() { ... }
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| 无 | 纯 Rust 实现，无外部依赖 | - |

### 5.2 宿主 API 交互
通过上层模块获取输入:
- `csi_get_presence()` → presence
- `csi_get_motion_energy()` → motion
- `csi_get_bpm_breathing()` → breathing
- `csi_get_bpm_heartrate()` → heartrate
- `csi_get_n_persons()` → n_persons
- `csi_get_timestamp()` → time_bucket (派生)

### 5.3 外部相干性设置
```rust
pub fn set_coherence(&mut self, coh: f32) {
    self.coherence = coh;
}
```

### 5.4 与其他模块关系
```
aut_psycho_symbolic.rs
├── 输入: 8 维特征向量
├── 依赖: coherence.rs (相干性输入)
├── 相关: aut_self_healing_mesh.rs (同属 Autonomous Systems)
└── 输出: 880-883 系列事件
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 静态可变事件缓冲区
```rust
static mut EVENTS: [(i32, f32); MAX_EVENTS] = [(0, 0.0); MAX_EVENTS];
```
- **风险**: 使用 `unsafe` 和 `static mut`
- **缓解**: 单线程 WASM 环境相对安全

#### 6.1.2 规则硬编码
- **风险**: 16 条规则编译时固定，无法动态更新
- **影响**: 不适应特定环境或新场景
- **缓解**: 考虑从 host 加载规则配置

#### 6.1.3 阈值固定
- **风险**: 运动阈值 200.0 等固定值可能不适应所有环境
- **影响**: 误报或漏报
- **缓解**: 引入自适应阈值

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 所有规则不匹配 | 返回空事件列表 |
| 多个规则触发同一结论 | 取最高置信度 |
| 矛盾对同时触发 | 发送 CONTRADICTION，保留高置信度 |
| coherence 未设置 | 默认为 1.0 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **动态规则加载**: 支持从 host 加载规则配置
2. **自适应阈值**: 根据环境历史调整阈值
3. **规则优先级**: 添加规则优先级打破平局

#### 6.3.2 长期改进
1. **模糊推理**: 引入模糊逻辑处理不确定性
2. **贝叶斯网络**: 使用概率图模型替代规则系统
3. **在线学习**: 根据反馈调整规则权重

#### 6.3.3 代码优化
```rust
// 建议: 使用 const generic 参数化
pub struct PsychoSymbolicEngine<const N_RULES: usize = 16> {
    // ...
}

// 建议: 规则配置结构体
pub struct RuleConfig {
    pub conditions: [(u8, CmpOp, f32); 4],
    pub conclusion: u8,
    pub base_confidence: f32,
}
```

### 6.4 性能特征
- **时间复杂度**: O(MAX_RULES × CONDS_PER_RULE) = 64 次比较/帧
- **空间复杂度**: O(1) ≈ 32 字节
- **WASM 预算**: < 10ms (H 级预算)
- **规则评估**: 位图操作 + 浮点比较

### 6.5 知识工程分析

#### 6.5.1 规则覆盖度
- **16 条规则** 覆盖常见场景
- **4 个条件槽** 足够表达大多数约束
- **矛盾对** 覆盖明显的互斥关系

#### 6.5.2 置信度设计
- **基础置信度**: 0.5 - 0.95，反映规则可靠性
- **质量传播**: 乘法模型，快速衰减
- **阈值设计**: 经验值，需场景验证

#### 6.5.3 扩展性
- **最大规则**: 16（u16 位图限制）
- **最大结论**: 255（u8）
- **特征维度**: 8（当前设计）

---

## 7. 参考文档

- [ADR-041] Autonomous Systems Module Specification
- Expert Systems: Principles and Programming (Giarratano & Riley)
- Forward Chaining vs Backward Chaining in Rule-Based Systems
- ESP32-S3 Technical Reference Manual
