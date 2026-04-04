# Alert Generator 深度研究文档

## 文件信息
- **源文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/generator.rs`
- **文件大小**: 9,263 bytes
- **行数**: 288 行
- **所属模块**: `wifi-densepose-mat::alerting`

---

## 1. 场景与职责

### 1.1 核心定位
`AlertGenerator` 是 WiFi-DensePose MAT 系统的**警报内容生成引擎**，负责将原始幸存者检测数据转换为人类可读的、结构化的警报信息。它是连接"技术检测"与"人类救援行动"的桥梁。

### 1.2 业务场景
- **幸存者检测触发**: 当检测到新的幸存者或现有幸存者状态变化时生成警报
- **多类型警报**: 支持初始检测警报、升级警报、状态变更警报
- **救援指导**: 生成针对具体分诊状态的救援建议
- **区域感知**: 支持扫描区域名称映射，提供地理位置上下文

### 1.3 主要职责
1. **基础警报生成**: 从幸存者数据生成标准格式警报
2. **升级警报生成**: 当幸存者状况恶化时生成升级警报
3. **状态变更警报**: 追踪并报告幸存者分诊状态变化
4. **内容格式化**: 格式化生命体征、位置信息为人类可读文本
5. **救援建议**: 基于START分诊协议生成救援行动建议

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能方法 | 目的 | 使用场景 |
|---------|------|---------|
| `generate()` | 生成基础警报 | 首次检测到幸存者 |
| `generate_escalation()` | 生成升级警报 | 幸存者状况恶化 |
| `generate_status_change()` | 生成状态变更警报 | 分诊状态变化 |
| `register_zone()` | 注册区域名称 | 提供地理上下文 |

### 2.2 警报内容结构

警报内容包含以下关键信息维度：

```
┌─────────────────────────────────────────────────────────┐
│                    Alert Payload                        │
├─────────────────────────────────────────────────────────┤
│  Title: "{TriageStatus} Survivor Detected - {Zone}"    │
├─────────────────────────────────────────────────────────┤
│  Message:                                               │
│    - Survivor ID                                        │
│    - Zone 信息                                          │
│    - Triage 状态                                        │
│    - 置信度                                             │
│    - 生命体征详情 (呼吸、心跳、移动)                      │
│    - 位置信息 (坐标、深度、不确定性)                      │
├─────────────────────────────────────────────────────────┤
│  Recommended Action: 基于Triage的救援建议               │
├─────────────────────────────────────────────────────────┤
│  Metadata: zone_id, confidence                          │
└─────────────────────────────────────────────────────────┘
```

### 2.3 分诊状态与救援建议映射

| TriageStatus | 优先级 | 救援建议 |
|-------------|--------|---------|
| Immediate | Critical | 立即部署重型救援队，准备气道管理和重症监护 |
| Delayed | High | 需要救援队，标记位置，监测状态变化 |
| Minor | Medium | 低优先级，引导自行撤离 |
| Deceased | Low | 标记位置用于遗体回收，不分配救援资源 |
| Unknown | Medium | 需要额外评估，部署侦察队确认状态 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct AlertGenerator {
    /// 区域名称查找表 (zone_id -> 区域名称)
    zone_names: std::collections::HashMap<ScanZoneId, String>,
}
```

**设计决策**: 使用简单的HashMap而非数据库，因为区域信息在灾害事件期间相对稳定，且需要快速查询。

### 3.2 关键流程

#### 3.2.1 基础警报生成流程 (`generate`)

**代码路径** (行28-33):
```rust
pub fn generate(&self, survivor: &Survivor) -> Result<Alert, MatError> {
    // 1. 从分诊状态推导优先级
    let priority = Priority::from_triage(survivor.triage_status());
    
    // 2. 创建警报内容载荷
    let payload = self.create_payload(survivor);
    
    // 3. 构建并返回Alert
    Ok(Alert::new(survivor.id().clone(), priority, payload))
}
```

#### 3.2.2 警报内容创建流程 (`create_payload`)

**代码路径** (行99-135):
```rust
fn create_payload(&self, survivor: &Survivor) -> AlertPayload {
    // 1. 区域名称解析
    let zone_name = self.zone_names
        .get(survivor.zone_id())
        .map(String::as_str)
        .unwrap_or("Unknown Zone");

    // 2. 标题生成
    let title = format!("{} Survivor Detected - {}", 
        survivor.triage_status(), zone_name);

    // 3. 信息格式化
    let vital_info = self.format_vital_signs(survivor);
    let location_info = self.format_location(survivor);

    // 4. 消息体组装
    let message = format!(
        "Survivor ID: {}\nZone: {}\nTriage: {}\nConfidence: {:.0}%\n\n\
         Vital Signs:\n{}\n\nLocation:\n{}",
        survivor.id(), zone_name, survivor.triage_status(),
        survivor.confidence() * 100.0, vital_info, location_info
    );

    // 5. 构建Payload
    AlertPayload::new(title, message, survivor.triage_status().clone())
        .with_action(recommended_action)
        .with_metadata("zone_id", survivor.zone_id().to_string())
        .with_metadata("confidence", format!("{:.2}", survivor.confidence()))
}
```

#### 3.2.3 生命体征格式化 (`format_vital_signs`)

**代码路径** (行138-170):
```rust
fn format_vital_signs(&self, survivor: &Survivor) -> String {
    let vitals = survivor.vital_signs();
    let mut lines = Vec::new();

    if let Some(reading) = vitals.latest() {
        // 呼吸信息
        if let Some(breathing) = &reading.breathing {
            lines.push(format!(
                "  Breathing: {:.1} BPM ({:?})",
                breathing.rate_bpm, breathing.pattern_type
            ));
        } else {
            lines.push("  Breathing: Not detected".to_string());
        }

        // 心跳信息
        if let Some(heartbeat) = &reading.heartbeat {
            lines.push(format!(
                "  Heartbeat: {:.0} BPM ({:?})",
                heartbeat.rate_bpm, heartbeat.strength
            ));
        }

        // 移动信息
        lines.push(format!(
            "  Movement: {:?} (intensity: {:.1})",
            reading.movement.movement_type,
            reading.movement.intensity
        ));
    } else {
        lines.push("  No recent readings".to_string());
    }

    lines.join("\n")
}
```

**输出示例**:
```
Vital Signs:
  Breathing: 16.0 BPM (Normal)
  Heartbeat: 72 BPM (Strong)
  Movement: Gross (intensity: 0.8)
```

#### 3.2.4 位置信息格式化 (`format_location`)

**代码路径** (行173-193):
```rust
fn format_location(&self, survivor: &Survivor) -> String {
    match survivor.location() {
        Some(loc) => {
            // 深度描述
            let depth_str = if loc.is_buried() {
                format!("{:.1}m below surface", loc.depth())
            } else {
                "At surface level".to_string()
            };

            format!(
                "  Position: ({:.1}, {:.1})\n\
                 Depth: {}\n\
                 Uncertainty: ±{:.1}m",
                loc.x, loc.y, depth_str,
                loc.uncertainty.horizontal_error
            )
        }
        None => "  Position not yet determined".to_string(),
    }
}
```

**输出示例**:
```
Location:
  Position: (12.5, 34.2)
  Depth: 2.5m below surface
  Uncertainty: ±2.0m
```

#### 3.2.5 升级警报生成 (`generate_escalation`)

**代码路径** (行36-55):
```rust
pub fn generate_escalation(
    &self,
    survivor: &Survivor,
    reason: &str,
) -> Result<Alert, MatError> {
    let mut payload = self.create_payload(survivor);
    
    // 修改标题和消息，添加升级标记
    payload.title = format!("ESCALATED: {}", payload.title);
    payload.message = format!(
        "{}\n\nReason for escalation: {}",
        payload.message, reason
    );

    // 升级后的优先级至少为High
    let priority = match survivor.triage_status() {
        TriageStatus::Immediate => Priority::Critical,
        _ => Priority::High,
    };

    Ok(Alert::new(survivor.id().clone(), priority, payload))
}
```

#### 3.2.6 状态变更警报生成 (`generate_status_change`)

**代码路径** (行58-96):
```rust
pub fn generate_status_change(
    &self,
    survivor: &Survivor,
    previous_status: &TriageStatus,
) -> Result<Alert, MatError> {
    let mut payload = self.create_payload(survivor);

    // 标题反映状态变化
    payload.title = format!(
        "Status Change: {} → {}",
        previous_status, survivor.triage_status()
    );

    // 判断是恶化还是好转
    let is_upgrade = survivor.triage_status().priority() < previous_status.priority();

    if is_upgrade {
        // 恶化情况使用URGENT标记
        payload.message = format!(
            "URGENT: Survivor condition has WORSENED.\n{}\n\n\
             Previous: {}\nCurrent: {}",
            payload.message, previous_status, survivor.triage_status()
        );
    } else {
        payload.message = format!(
            "Survivor condition has improved.\n{}\n\n\
             Previous: {}\nCurrent: {}",
            payload.message, previous_status, survivor.triage_status()
        );
    }

    // 优先级调整
    let priority = if is_upgrade {
        Priority::from_triage(survivor.triage_status())
    } else {
        Priority::Medium  // 好转情况降低优先级
    };

    Ok(Alert::new(survivor.id().clone(), priority, payload))
}
```

### 3.3 救援建议生成逻辑

**代码路径** (行196-220):
```rust
fn recommend_action(&self, survivor: &Survivor) -> String {
    match survivor.triage_status() {
        TriageStatus::Immediate => {
            "IMMEDIATE RESCUE REQUIRED. Deploy heavy rescue team. \
             Prepare for airway management and critical care on extraction."
        }
        TriageStatus::Delayed => {
            "Rescue team required. Mark location. Provide reassurance \
             if communication is possible. Monitor for status changes."
        }
        TriageStatus::Minor => {
            "Lower priority. Guide to extraction if conscious and mobile. \
             Assign walking wounded assistance team."
        }
        TriageStatus::Deceased => {
            "Mark location for recovery. Do not allocate rescue resources. \
             Document for incident report."
        }
        TriageStatus::Unknown => {
            "Requires additional assessment. Deploy scout team with \
             enhanced detection equipment to confirm status."
        }
    }
    .to_string()
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `Alert` | `domain/alert.rs:216` | 警报实体 |
| `AlertPayload` | `domain/alert.rs:103` | 警报内容载荷 |
| `Priority` | `domain/alert.rs:40` | 优先级枚举 |
| `Survivor` | `domain/survivor.rs:175` | 幸存者实体 |
| `TriageStatus` | `domain/triage.rs:11` | 分诊状态 |
| `ScanZoneId` | `domain/scan_zone.rs` | 扫描区域ID |
| `MatError` | `lib.rs:159` | 错误类型 |

### 4.2 调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│                    AlertGenerator                           │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │  generate   │  │generate_escalation│ │generate_status_ │ │
│  │             │  │                 │  │    change       │ │
│  └──────┬──────┘  └────────┬────────┘  └────────┬────────┘ │
│         │                  │                    │          │
│         └──────────────────┼────────────────────┘          │
│                            ▼                               │
│                   ┌─────────────────┐                      │
│                   │  create_payload │                      │
│                   └────────┬────────┘                      │
│                            │                               │
│         ┌──────────────────┼──────────────────┐           │
│         ▼                  ▼                  ▼           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐   │
│  │format_vital_│    │format_      │    │recommend_   │   │
│  │   signs     │    │ location    │    │   action    │   │
│  └─────────────┘    └─────────────┘    └─────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 4.3 上游调用方

| 调用方 | 位置 | 调用方式 |
|--------|------|---------|
| `AlertDispatcher::generate_alert()` | `alerting/dispatcher.rs:60-62` | `self.generator.generate(survivor)` |

### 4.4 测试覆盖

**测试用例** (行229-287):
1. `test_generate_alert`: 验证基础警报生成
2. `test_escalation_alert`: 验证升级警报标题包含"ESCALATED"且优先级正确
3. `test_status_change_alert`: 验证状态变更警报标题包含"Status Change"

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| Crate | 用途 |
|-------|------|
| `chrono` | 时间处理(通过测试用例) |

### 5.2 配置集成

`AlertGenerator` 本身无独立配置，依赖：
- `Survivor` 实体提供完整数据
- `register_zone()` 方法动态注册区域名称

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| 硬编码文本 | 低 | 救援建议文本硬编码，不支持国际化 |
| 无模板系统 | 中 | 消息格式固定，无法自定义 |
| 区域名称内存存储 | 低 | 大量区域时内存占用增加 |
| 无历史趋势分析 | 中 | 未利用生命体征历史数据生成趋势警报 |

### 6.2 边界条件

| 场景 | 当前行为 | 建议 |
|------|---------|------|
| 无区域名称注册 | 显示"Unknown Zone" | 正确行为 |
| 无生命体征数据 | 显示"No recent readings" | 正确行为 |
| 无位置信息 | 显示"Position not yet determined" | 正确行为 |
| 置信度极低 | 仍生成警报 | 考虑添加置信度阈值过滤 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **国际化支持 (i18n)**
```rust
pub struct AlertGenerator {
    zone_names: HashMap<ScanZoneId, String>,
    locale: String,  // 新增
    translations: Arc<dyn TranslationProvider>,  // 新增
}

fn recommend_action(&self, survivor: &Survivor) -> String {
    let key = match survivor.triage_status() {
        TriageStatus::Immediate => "action.immediate",
        TriageStatus::Delayed => "action.delayed",
        // ...
    };
    self.translations.get(key, &self.locale)
}
```

2. **模板化消息生成**
```rust
pub struct AlertTemplate {
    title_template: String,
    message_template: String,
}

impl AlertGenerator {
    pub fn with_template(mut self, template: AlertTemplate) -> Self {
        self.template = Some(template);
        self
    }
}
```

3. **生命体征趋势分析**
```rust
fn analyze_trend(&self, survivor: &Survivor) -> Option<String> {
    let history = survivor.vital_signs();
    if history.len() < 3 {
        return None;
    }
    
    // 分析呼吸率趋势
    let breathing_trend = history.all().windows(2).map(|w| {
        w[1].breathing.as_ref()?.rate_bpm - w[0].breathing.as_ref()?.rate_bpm
    }).collect::<Vec<_>>();
    
    // 生成趋势描述
    if breathing_trend.iter().all(|&t| t > 2.0) {
        Some("Breathing rate increasing - possible distress".to_string())
    } else {
        None
    }
}
```

#### 6.3.2 长期架构改进

1. **富媒体警报**: 支持附加图像、地图坐标链接
2. **多渠道适配**: 为短信、邮件、推送通知生成不同格式的内容
3. **AI辅助建议**: 基于历史救援数据优化建议内容
4. **动态优先级调整**: 考虑时间、天气、资源可用性等因素

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 清晰的函数划分，良好的命名 |
| 可测试性 | ★★★★★ | 纯函数设计，易于测试 |
| 可维护性 | ★★★★☆ | 硬编码文本需改进 |
| 扩展性 | ★★★☆☆ | 模板化后可进一步提升 |
| 性能 | ★★★★★ | 无复杂计算，内存分配合理 |

---

## 7. 相关文件索引

| 文件 | 路径 | 关系 |
|------|------|------|
| mod.rs | `alerting/mod.rs:7` | 模块导出 `AlertGenerator` |
| dispatcher.rs | `alerting/dispatcher.rs:48` | 组合使用 |
| alert.rs | `domain/alert.rs` | 核心实体定义 |
| survivor.rs | `domain/survivor.rs` | 数据源实体 |
| triage.rs | `domain/triage.rs` | 分诊状态定义 |
| vital_signs.rs | `domain/vital_signs.rs` | 生命体征定义 |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
