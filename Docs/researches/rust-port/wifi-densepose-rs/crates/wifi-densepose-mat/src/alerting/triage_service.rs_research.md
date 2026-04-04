# Triage Service 深度研究文档

## 文件信息
- **源文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/triage_service.rs`
- **文件大小**: 9,363 bytes
- **行数**: 317 行
- **所属模块**: `wifi-densepose-mat::alerting`

---

## 1. 场景与职责

### 1.1 核心定位
`TriageService` 是 WiFi-DensePose MAT 系统的**分诊计算引擎**，实现了基于 START（Simple Triage and Rapid Treatment）协议的自动化分诊分类。它是将原始生命体征数据转换为救援优先级的核心决策组件。

### 1.2 业务场景
- **大规模伤亡事件 (MCI)**: 地震、建筑倒塌等需要快速分类大量幸存者
- **动态优先级调整**: 根据生命体征变化实时更新分诊状态
- **资源规划**: 评估整体事件严重程度，指导救援资源调配

### 1.3 主要职责
1. **个体分诊计算**: 基于生命体征计算单个幸存者的分诊状态
2. **升级决策**: 判断是否需要提升幸存者的分诊级别
3. **大规模伤亡评估**: 统计和分析整体事件规模
4. **优先级计算**: 综合多种因素计算警报优先级
5. **资源需求估算**: 基于分诊分布估算所需救援资源

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键特性 |
|---------|------|---------|
| `calculate_triage()` | 计算分诊状态 | 代理到 `TriageCalculator` |
| `should_upgrade()` | 判断是否需要升级 | 结合恶化趋势判断 |
| `upgrade_status()` | 执行状态升级 | Minor→Delayed→Immediate |
| `evaluate_mass_casualty()` | 大规模伤亡评估 | 统计各分诊级别数量 |
| `PriorityCalculator::calculate_with_factors()` | 综合优先级计算 | 考虑恶化、时间、深度因素 |

### 2.2 START 分诊协议映射

| 分诊状态 | 颜色 | RPM 标准 | 优先级 |
|---------|------|---------|--------|
| Immediate | 红色 | 呼吸>30或<10，无脉搏，无法执行指令 | Critical |
| Delayed | 黄色 | 正常呼吸，有脉搏，可执行指令，非生命威胁 | High |
| Minor | 绿色 | 可行走，轻微伤 | Medium |
| Deceased | 黑色 | 无生命体征，或清理气道后无呼吸 | Low |
| Unknown | 灰色 | 数据不足无法分类 | Medium |

> **RPM**: Respiration（呼吸）、Perfusion（灌注/脉搏）、Mental status（意识状态）

### 2.3 大规模伤亡严重程度分级

| 严重程度 | 条件 | 说明 |
|---------|------|------|
| Critical | Immediate ≥ 10 或 危重比例 > 50% | 灾难性事件 |
| Major | Immediate ≥ 5 或 危重比例 > 30% | 重大事件 |
| Moderate | Immediate ≥ 1 或 危重比例 > 10% | 中等事件 |
| Minimal | 其他情况 | 可控事件 |

### 2.4 资源需求分级

基于分诊分布估算所需救援人员数量：
- Immediate: 每人需 4 名救援人员
- Delayed: 每人需 2 名救援人员  
- Minor: 每人需 0.5 名救援人员

| 资源级别 | 救援人员需求 | 响应类型 |
|---------|-------------|---------|
| MutualAid | ≥ 100 | 区域互助 |
| MultiAgency | ≥ 50 | 多机构协调 |
| Enhanced | ≥ 20 | 增强响应 |
| Standard | ≥ 5 | 标准响应 |
| Minimal | < 5 | 最小响应 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 TriageService

```rust
/// Service for triage operations
pub struct TriageService;
```

**设计决策**: 使用单元结构体（zero-sized type），因为所有操作都是纯函数，无需状态存储。

#### 3.1.2 MassCasualtyAssessment

```rust
#[derive(Debug, Clone)]
pub struct MassCasualtyAssessment {
    pub total: u32,           // 总幸存者数
    pub immediate: u32,       // 立即救治（红色）
    pub delayed: u32,         // 延迟救治（黄色）
    pub minor: u32,           // 轻微伤（绿色）
    pub deceased: u32,        // 死亡（黑色）
    pub unknown: u32,         // 未知
    pub severity: SeverityLevel,    // 严重程度
    pub resource_level: ResourceLevel,  // 资源需求
}
```

#### 3.1.3 枚举定义

```rust
pub enum SeverityLevel {
    Minimal,    // 极少危重患者
    Moderate,   // 部分危重，可控
    Major,      // 大量危重，挑战大
    Critical,   // 危重患者数量压倒性
}

pub enum ResourceLevel {
    Minimal,      // 标准响应足够
    Standard,     // 需要标准响应
    Enhanced,     // 需要增强响应
    MultiAgency,  // 需要多机构协调
    MutualAid,    // 需要区域互助
}
```

### 3.2 关键流程

#### 3.2.1 大规模伤亡评估流程 (`evaluate_mass_casualty`)

**代码路径** (行31-63):
```rust
pub fn evaluate_mass_casualty(survivors: &[&Survivor]) -> MassCasualtyAssessment {
    let total = survivors.len() as u32;
    
    // 1. 统计各分诊级别数量
    let (mut immediate, mut delayed, mut minor, mut deceased, mut unknown) = 
        (0u32, 0u32, 0u32, 0u32, 0u32);
    
    for survivor in survivors {
        match survivor.triage_status() {
            TriageStatus::Immediate => immediate += 1,
            TriageStatus::Delayed => delayed += 1,
            TriageStatus::Minor => minor += 1,
            TriageStatus::Deceased => deceased += 1,
            TriageStatus::Unknown => unknown += 1,
        }
    }

    // 2. 计算严重程度
    let severity = Self::calculate_severity(immediate, delayed, total);
    
    // 3. 计算资源需求
    let resource_level = Self::calculate_resource_level(immediate, delayed, minor);

    MassCasualtyAssessment { total, immediate, delayed, minor, deceased, unknown, severity, resource_level }
}
```

#### 3.2.2 严重程度计算算法 (`calculate_severity`)

**代码路径** (行66-82):
```rust
fn calculate_severity(immediate: u32, delayed: u32, total: u32) -> SeverityLevel {
    if total == 0 {
        return SeverityLevel::Minimal;
    }

    // 计算危重患者比例
    let critical_ratio = (immediate + delayed) as f64 / total as f64;

    if immediate >= 10 || critical_ratio > 0.5 {
        SeverityLevel::Critical
    } else if immediate >= 5 || critical_ratio > 0.3 {
        SeverityLevel::Major
    } else if immediate >= 1 || critical_ratio > 0.1 {
        SeverityLevel::Moderate
    } else {
        SeverityLevel::Minimal
    }
}
```

**算法特点**:
- 双重阈值：绝对数量和相对比例
- 短路求值：高优先级条件先判断
- 边界处理：空列表返回 Minimal

#### 3.2.3 资源需求计算算法 (`calculate_resource_level`)

**代码路径** (行85-102):
```rust
fn calculate_resource_level(immediate: u32, delayed: u32, minor: u32) -> ResourceLevel {
    // 资源需求计算模型
    // Immediate: 4 rescuers each
    // Delayed: 2 rescuers each
    // Minor: 0.5 rescuers each
    let rescuers_needed = immediate * 4 + delayed * 2 + minor / 2;

    match rescuers_needed {
        n if n >= 100 => ResourceLevel::MutualAid,
        n if n >= 50 => ResourceLevel::MultiAgency,
        n if n >= 20 => ResourceLevel::Enhanced,
        n if n >= 5 => ResourceLevel::Standard,
        _ => ResourceLevel::Minimal,
    }
}
```

**资源模型假设**:
| 分诊级别 | 救援人员/人 | 说明 |
|---------|------------|------|
| Immediate | 4 | 需要气道管理、止血、搬运 |
| Delayed | 2 | 需要固定、监护 |
| Minor | 0.5 | 仅需引导、简单处理 |

#### 3.2.4 综合优先级计算 (`PriorityCalculator::calculate_with_factors`)

**代码路径** (行115-150):
```rust
pub fn calculate_with_factors(
    status: &TriageStatus,
    deteriorating: bool,              // 是否恶化
    time_since_detection_mins: u64,   // 检测后经过时间
    depth_meters: Option<f64>,        // 埋藏深度
) -> Priority {
    // 1. 基础优先级
    let base_priority = Priority::from_triage(status);

    // 2. 恶化因素调整
    let priority = if deteriorating && base_priority != Priority::Critical {
        match base_priority {
            Priority::High => Priority::Critical,
            Priority::Medium => Priority::High,
            Priority::Low => Priority::Medium,
            Priority::Critical => Priority::Critical,
        }
    } else {
        base_priority
    };

    // 3. 时间因素调整（超过30分钟且为Medium时升级）
    let priority = if time_since_detection_mins > 30 && priority == Priority::Medium {
        Priority::High
    } else {
        priority
    };

    // 4. 深度因素调整（超过3米且为High时升级）
    if let Some(depth) = depth_meters {
        if depth > 3.0 && priority == Priority::High {
            return Priority::Critical;
        }
    }

    priority
}
```

**优先级升级规则**:

| 因素 | 条件 | 升级效果 |
|------|------|---------|
| 恶化趋势 | deteriorating=true | 升一级（Critical封顶） |
| 时间延迟 | > 30分钟 | Medium → High |
| 埋藏深度 | > 3米 | High → Critical |

### 3.3 MassCasualtyAssessment 辅助方法

**代码路径** (行174-196):
```rust
impl MassCasualtyAssessment {
    /// 获取存活幸存者数量
    pub fn living(&self) -> u32 {
        self.immediate + self.delayed + self.minor
    }

    /// 获取需要主动救援的数量
    pub fn needs_rescue(&self) -> u32 {
        self.immediate + self.delayed
    }

    /// 生成摘要文本
    pub fn summary(&self) -> String {
        format!(
            "MCI Assessment:\n\
             Total: {} (Living: {}, Deceased: {})\n\
             Immediate: {}, Delayed: {}, Minor: {}\n\
             Severity: {:?}, Resources: {:?}",
            self.total, self.living(), self.deceased,
            self.immediate, self.delayed, self.minor,
            self.severity, self.resource_level
        )
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `Priority` | `domain/alert.rs:40` | 警报优先级 |
| `Survivor` | `domain/survivor.rs:175` | 幸存者实体 |
| `TriageStatus` | `domain/triage.rs:11` | 分诊状态枚举 |
| `VitalSignsReading` | `domain/vital_signs.rs:46` | 生命体征读数 |
| `TriageCalculator` | `domain/triage.rs:84` | 核心分诊计算 |

### 4.2 调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│                    TriageService                            │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │calculate_   │  │  should_    │  │ evaluate_mass_      │ │
│  │  triage()   │  │  upgrade()  │  │   casualty()        │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────┘ │
│         │                │                    │            │
│         └────────────────┼────────────────────┘            │
│                          ▼                                 │
│              ┌─────────────────────┐                       │
│              │  TriageCalculator   │                       │
│              │   (domain/triage)   │                       │
│              └─────────────────────┘                       │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────┼─────────────────────────────┐
│              PriorityCalculator                           │
├─────────────────────────────┼─────────────────────────────┤
│  ┌──────────────────────────┼──────────────────────────┐  │
│  │    calculate_with_factors (多因素优先级计算)         │  │
│  └──────────────────────────┼──────────────────────────┘  │
│                             │                             │
│         ┌───────────────────┼───────────────────┐        │
│         ▼                   ▼                   ▼        │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │  恶化因素    │    │  时间因素    │    │  深度因素    │  │
│  └─────────────┘    └─────────────┘    └─────────────┘  │
└───────────────────────────────────────────────────────────┘
```

### 4.3 上游调用方

| 调用方 | 位置 | 调用方式 |
|--------|------|---------|
| `DisasterResponse::survivors_by_triage()` | `lib.rs:551` | 过滤幸存者列表 |
| 外部API | `api/` | 获取MCI评估报告 |

### 4.4 测试覆盖

**测试用例** (行228-316):
1. `test_calculate_triage`: 验证分诊计算
2. `test_priority_from_triage`: 验证优先级映射
3. `test_mass_casualty_assessment`: 验证MCI评估
4. `test_priority_with_factors`: 验证多因素优先级计算

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| Crate | 用途 |
|-------|------|
| `chrono` | 时间处理(测试用例) |

### 5.2 与 domain/triage 的关系

`TriageService` 是 `TriageCalculator` 的**服务层包装**：

| 层级 | 文件 | 职责 |
|------|------|------|
| 领域层 | `domain/triage.rs` | 核心分诊算法、START协议实现 |
| 服务层 | `alerting/triage_service.rs` | 应用服务、MCI评估、优先级计算 |

**代理模式示例**:
```rust
// TriageService 代理到 TriageCalculator
pub fn calculate_triage(vitals: &VitalSignsReading) -> TriageStatus {
    TriageCalculator::calculate(vitals)
}
```

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| 硬编码阈值 | 中 | 严重程度和资源分级阈值固定，不适应所有场景 |
| 资源模型简化 | 中 | 假设每个分诊级别固定资源需求，实际可能差异大 |
| 无历史趋势 | 中 | MCI评估仅基于当前快照，无趋势分析 |
| 单维度深度 | 低 | 仅考虑垂直深度，未考虑水平距离和障碍物 |

### 6.2 边界条件

| 场景 | 当前行为 | 评估 |
|------|---------|------|
| 空幸存者列表 | severity=Minimal, resource=Minimal | 正确 |
| 全为Deceased | critical_ratio=0, severity=Minimal | 可能低估 |
| 超大数量 (>u32) | 可能溢出 | 需检查 |
| depth=None | 跳过深度调整 | 正确 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **可配置阈值**
```rust
pub struct TriageConfig {
    pub critical_immediate_threshold: u32,
    pub critical_ratio_threshold: f64,
    pub time_escalation_minutes: u64,
    pub depth_escalation_meters: f64,
}

impl TriageService {
    pub fn with_config(config: TriageConfig) -> Self { ... }
}
```

2. **趋势分析**
```rust
pub fn evaluate_trend(
    &self,
    assessments: &[MassCasualtyAssessment],
) -> TrendAnalysis {
    // 分析严重程度变化趋势
    // 预测资源需求峰值
}
```

3. **地理因素**
```rust
pub fn calculate_with_location(
    &self,
    status: &TriageStatus,
    location: &Coordinates3D,
    base_station: &Coordinates3D,
) -> Priority {
    let horizontal_distance = location.horizontal_distance_to(base_station);
    let depth = location.depth();
    // 综合考虑距离和深度
}
```

#### 6.3.2 长期架构改进

1. **机器学习辅助**: 基于历史救援数据优化分诊准确性
2. **实时资源跟踪**: 集成实际可用资源数据，动态调整评估
3. **多机构协调**: 支持跨机构资源请求和分配
4. **预测模型**: 基于时间序列预测幸存者状态变化

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 清晰的逻辑分层，良好的命名 |
| 可测试性 | ★★★★★ | 纯函数设计，易于单元测试 |
| 算法准确性 | ★★★★☆ | START协议实现正确，阈值可配置性待提升 |
| 扩展性 | ★★★★☆ | 添加新因素需修改calculate_with_factors签名 |
| 性能 | ★★★★★ | O(n)复杂度，无非必要分配 |

---

## 7. 相关文件索引

| 文件 | 路径 | 关系 |
|------|------|------|
| mod.rs | `alerting/mod.rs:9` | 模块导出 |
| alert.rs | `domain/alert.rs` | Priority定义 |
| survivor.rs | `domain/survivor.rs` | Survivor实体 |
| triage.rs | `domain/triage.rs` | TriageCalculator、TriageStatus |
| vital_signs.rs | `domain/vital_signs.rs` | VitalSignsReading |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
