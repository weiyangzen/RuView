# Alert Dispatcher 深度研究文档

## 文件信息
- **源文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/alerting/dispatcher.rs`
- **文件大小**: 11,340 bytes
- **行数**: 376 行
- **所属模块**: `wifi-densepose-mat::alerting`

---

## 1. 场景与职责

### 1.1 核心定位
`AlertDispatcher` 是 WiFi-DensePose MAT 系统的**紧急警报调度中心**，负责将检测到的幸存者警报高效、可靠地分发给救援团队。它是连接"检测层"与"响应层"的关键枢纽。

### 1.2 业务场景
- **灾害救援场景**: 地震、建筑倒塌、雪崩、洪水等大规模伤亡事件
- **实时警报分发**: 当检测到幸存者生命体征时，立即生成并分发优先级警报
- **多级升级机制**: 长时间未响应的警报自动升级优先级
- **容量管理**: 防止警报积压导致关键信息被淹没

### 1.3 主要职责
1. **警报生命周期管理**: Pending → Acknowledged → InProgress → Resolved
2. **多渠道分发**: 支持控制台、音频等多种输出渠道
3. **智能升级**: 基于超时时间和容量的自动升级策略
4. **状态追踪**: 维护待处理警报的实时状态

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键特性 |
|---------|------|---------|
| `dispatch()` | 警报分发入口 | 异步处理、多Handler广播、容量检查 |
| `acknowledge()` | 警报确认 | 记录确认人和时间、状态变更 |
| `resolve()` | 警报解决 | 支持多种解决类型（获救、误报、死亡等） |
| `check_escalations()` | 超时升级检查 | 基于配置的超时时间自动升级 |
| `escalate_oldest()` | 容量触发升级 | 达到容量上限时升级最旧的10%警报 |

### 2.2 配置参数 (`AlertConfig`)

```rust
pub struct AlertConfig {
    pub audio_enabled: bool,              // 启用音频警报
    pub visual_enabled: bool,             // 启用视觉警报
    pub escalation_timeout_secs: u64,     // 升级超时（默认300秒/5分钟）
    pub max_pending_alerts: usize,        // 最大待处理警报数（默认50）
    pub auto_ack_secs: u64,               // 自动确认时间（0=禁用）
}
```

### 2.3 Handler 插件体系

系统采用**策略模式**实现可插拔的警报处理器：

| Handler | 用途 | 实现特点 |
|---------|------|---------|
| `ConsoleAlertHandler` | 控制台输出 | 使用emoji优先级指示器、格式化输出 |
| `AudioAlertHandler` | 音频警报 | 自动检测音频硬件、优先级音频模式 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct AlertDispatcher {
    config: AlertConfig,                                    // 配置
    generator: AlertGenerator,                             // 警报生成器
    pending_alerts: parking_lot::RwLock<HashMap<AlertId, Alert>>,  // 待处理警报
    handlers: Vec<Box<dyn AlertHandler>>,                  // 处理器链
}
```

**并发设计选择**:
- 使用 `parking_lot::RwLock` 替代标准库 `RwLock`：
  - 更小的内存占用
  - 更快的锁获取速度（无poisoning机制）
  - 更优的读写锁竞争处理

### 3.2 关键流程

#### 3.2.1 警报分发流程 (`dispatch`)

```
┌─────────────────┐
│  接收 Alert     │
└────────┬────────┘
         ▼
┌─────────────────┐
│ 存入pending_alerts │ ◄── RwLock写锁
└────────┬────────┘
         ▼
┌─────────────────┐
│  记录tracing日志  │
└────────┬────────┘
         ▼
┌─────────────────┐
│ 遍历所有Handler  │
│  执行handle()   │ ◄── 异步并发执行
└────────┬────────┘
         ▼
┌─────────────────┐
│ 检查容量上限     │
│ 触发escalate    │
└─────────────────┘
```

**代码路径** (行65-104):
```rust
pub async fn dispatch(&self, alert: Alert) -> Result<(), MatError> {
    let alert_id = alert.id().clone();
    let priority = alert.priority();

    // 1. 存储到待处理队列
    self.pending_alerts.write().insert(alert_id.clone(), alert.clone());

    // 2. 记录结构化日志
    tracing::info!(...);

    // 3. 广播到所有Handler
    for handler in &self.handlers {
        if let Err(e) = handler.handle(&alert).await {
            tracing::warn!(...);  // Handler失败不中断流程
        }
    }

    // 4. 容量检查与自动升级
    let pending_count = self.pending_alerts.read().len();
    if pending_count >= self.config.max_pending_alerts {
        self.escalate_oldest().await?;
    }
    Ok(())
}
```

#### 3.2.2 超时升级流程 (`check_escalations`)

**代码路径** (行161-190):
```rust
pub async fn check_escalations(&self) -> Result<u32, MatError> {
    let timeout_secs = self.config.escalation_timeout_secs as i64;
    
    // 阶段1: 收集需要升级的警报ID（读锁）
    let mut to_escalate = Vec::new();
    {
        let alerts = self.pending_alerts.read();
        for (id, alert) in alerts.iter() {
            if alert.needs_escalation(timeout_secs) {
                to_escalate.push(id.clone());
            }
        }
    } // 读锁在此释放

    // 阶段2: 执行升级（写锁）
    for id in to_escalate {
        let mut alerts = self.pending_alerts.write();
        if let Some(alert) = alerts.get_mut(&id) {
            alert.escalate();  // 提升优先级
            escalated += 1;
        }
    }
    Ok(escalated)
}
```

**设计亮点**: 使用"先收集后处理"模式最小化写锁持有时间，避免长时间阻塞读操作。

#### 3.2.3 容量触发升级 (`escalate_oldest`)

**策略**: 当待处理警报数达到上限时，升级最旧的10%（至少1个）

```rust
async fn escalate_oldest(&self) -> Result<(), MatError> {
    // 1. 读取所有警报及其创建时间
    let mut alerts: Vec<_> = self.pending_alerts.read()
        .iter()
        .map(|(id, alert)| (id.clone(), *alert.created_at()))
        .collect();

    // 2. 按创建时间排序（最旧在前）
    alerts.sort_by_key(|(_, created)| *created);

    // 3. 计算升级数量（10%或至少1个）
    let to_escalate = (alerts.len() / 10).max(1);

    // 4. 执行升级
    let mut pending = self.pending_alerts.write();
    for (id, _) in alerts.into_iter().take(to_escalate) {
        if let Some(alert) = pending.get_mut(&id) {
            alert.escalate();
        }
    }
}
```

### 3.3 Handler 实现细节

#### 3.3.1 ConsoleAlertHandler

**输出格式** (行240-259):
```
🔴 ALERT ==================================================
ID: 550e8400-e29b-41d4-a716-446655440000
Priority: Critical
Title: Immediate Survivor Detected - Zone A
==========================================================
Survivor ID: ...
Zone: Zone A
Triage: Immediate
...
==========================================================
Recommended Action: IMMEDIATE RESCUE REQUIRED...
==========================================================
```

**优先级Emoji映射**:
- Critical: 🔴 (红色)
- High: 🟠 (橙色)
- Medium: 🟡 (黄色)
- Low: 🔵 (蓝色)

#### 3.3.2 AudioAlertHandler

**音频可用性检测** (行274-277):
```rust
let audio_available = std::env::var("DISPLAY").is_ok()      // X11/Wayland显示环境
    || std::env::var("PULSE_SERVER").is_ok();               // PulseAudio服务器
```

**音频模式映射** (来自 `Priority::audio_pattern`):
- Critical: `rapid_beep` (连续快速蜂鸣)
- High: `double_beep` (双蜂鸣)
- Medium: `single_beep` (单蜂鸣)
- Low: `soft_tone` (柔和音调)

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `Alert` | `domain/alert.rs` | 警报实体定义 |
| `AlertId` | `domain/alert.rs:11` | 警报唯一标识符(UUID包装) |
| `Priority` | `domain/alert.rs:40` | 优先级枚举 |
| `Survivor` | `domain/survivor.rs:175` | 幸存者实体 |
| `AlertGenerator` | `alerting/generator.rs:9` | 警报生成器 |
| `MatError` | `lib.rs:159` | 统一错误类型 |

### 4.2 外部依赖

| Crate | 用途 |
|-------|------|
| `parking_lot` | 高性能并发原语(RwLock) |
| `async-trait` | 异步trait支持 |
| `tracing` | 结构化日志 |
| `chrono` | 时间处理(通过Alert) |

### 4.3 调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│                    AlertDispatcher                          │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   dispatch   │  │ acknowledge  │  │     resolve      │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
│         │                 │                   │            │
│         ▼                 ▼                   ▼            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │              pending_alerts: RwLock<HashMap>          │ │
│  └──────────────────────────────────────────────────────┘ │
│         │                                                 │
│         ▼                                                 │
│  ┌──────────────────────────────────────────────────────┐ │
│  │              handlers: Vec<Box<dyn AlertHandler>>     │ │
│  └──────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
   ┌─────────────┐    ┌─────────────┐    ┌──────────────┐
   │   Console   │    │    Audio    │    │  (扩展点)    │
   │   Handler   │    │   Handler   │    │              │
   └─────────────┘    └─────────────┘    └──────────────┘
```

### 4.4 测试覆盖

**测试用例** (行320-375):
1. `test_dispatch_alert`: 验证基本分发功能
2. `test_acknowledge_alert`: 验证确认流程
3. `test_resolve_alert`: 验证解决流程及状态变更

---

## 5. 依赖与外部交互

### 5.1 上游调用方

| 调用方 | 位置 | 调用方式 |
|--------|------|---------|
| `DisasterResponse::scan_cycle()` | `lib.rs:451-536` | `alert_dispatcher.dispatch(alert).await` |
| `DisasterResponse::new()` | `lib.rs:306` | 初始化时创建Dispatcher |

### 5.2 下游依赖

| 依赖 | 交互方式 |
|------|---------|
| `AlertGenerator` | 组合关系，用于生成警报 |
| `AlertHandler` trait | 插件体系，支持自定义处理器 |
| `tracing` | 结构化日志输出 |

### 5.3 配置集成

`AlertConfig` 通过 `DisasterConfig` 级联配置:
```rust
// lib.rs:218
pub alert_config: AlertConfig,

// lib.rs:230
alert_config: AlertConfig::default(),

// lib.rs:311
let alert_dispatcher = AlertDispatcher::new(config.alert_config.clone());
```

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险点 | 严重程度 | 说明 |
|--------|---------|------|
| Handler失败静默处理 | 中 | 行82-89: Handler错误仅记录warn日志，可能丢失关键警报 |
| 无持久化机制 | 高 | 系统重启后所有待处理警报丢失 |
| 内存无上限 | 中 | pending_alerts无硬限制，极端情况下可能OOM |
| 单节点设计 | 中 | 无分布式支持，无法横向扩展 |

### 6.2 边界条件

| 场景 | 当前行为 | 建议 |
|------|---------|------|
| 重复alert_id插入 | 覆盖旧值 (HashMap行为) | 应检查是否存在，避免状态丢失 |
| 0个Handler | 静默分发成功 | 应至少警告无Handler配置 |
| 容量达到max_pending | 升级最旧10% | 可考虑拒绝新警报或通知管理员 |
| 确认不存在的alert | 返回Err | 正确行为 |

### 6.3 改进建议

#### 6.3.1 短期改进

1. **Handler失败重试机制**
```rust
// 建议实现
for handler in &self.handlers {
    for attempt in 0..3 {
        match handler.handle(&alert).await {
            Ok(()) => break,
            Err(e) if attempt < 2 => {
                tracing::warn!("Retry {}/3 for handler {}", attempt + 1, handler.name());
                tokio::time::sleep(Duration::from_millis(100)).await;
            }
            Err(e) => {
                tracing::error!("Handler {} failed after retries: {}", handler.name(), e);
                // 考虑发送到备用Handler或持久化队列
            }
        }
    }
}
```

2. **添加持久化支持**
```rust
pub trait AlertStore: Send + Sync {
    async fn save(&self, alert: &Alert) -> Result<(), MatError>;
    async fn load_pending(&self) -> Result<Vec<Alert>, MatError>;
    async fn delete(&self, alert_id: &AlertId) -> Result<(), MatError>;
}
```

3. **指标监控集成**
```rust
// 添加prometheus指标
static PENDING_ALERTS: Lazy<IntGauge> = Lazy::new(|| {
    IntGauge::new("mat_pending_alerts", "Number of pending alerts").unwrap()
});

static ALERTS_DISPATCHED: Lazy<Counter> = Lazy::new(|| {
    Counter::new("mat_alerts_dispatched_total", "Total alerts dispatched").unwrap()
});
```

#### 6.3.2 长期架构改进

1. **引入消息队列**: 使用Redis/RabbitMQ实现警报的可靠投递
2. **支持Webhook/短信/邮件**: 扩展Handler生态系统
3. **分布式锁**: 多实例部署时的警报去重
4. **警报聚合**: 同一区域的多个幸存者合并为批量警报

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ★★★★★ | 清晰的命名、良好的注释 |
| 可测试性 | ★★★★☆ | 依赖注入友好，但缺少Mock示例 |
| 并发安全 | ★★★★☆ | 正确使用RwLock，但可优化锁粒度 |
| 错误处理 | ★★★☆☆ | Handler错误静默处理需改进 |
| 扩展性 | ★★★★★ | Handler trait设计良好 |

---

## 7. 相关文件索引

| 文件 | 路径 | 关系 |
|------|------|------|
| mod.rs | `alerting/mod.rs` | 模块导出 |
| generator.rs | `alerting/generator.rs` | 被组合使用 |
| triage_service.rs | `alerting/triage_service.rs` | 同模块服务 |
| alert.rs | `domain/alert.rs` | 核心实体定义 |
| survivor.rs | `domain/survivor.rs` | 警报来源实体 |
| lib.rs | `lib.rs` | 主集成点 |

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (k2p5)*
