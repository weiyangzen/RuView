# lifecycle.rs 深度研究文档

## 场景与职责

`lifecycle.rs` 实现了幸存者跟踪的生命周期状态机，管理跟踪对象从创建到终止的完整生命周期。这是WiFi DensePose系统中跟踪可靠性的关键组件，确保只有经过确认的幸存者才会被报告，同时优雅处理信号丢失和重识别场景。

**核心职责：**
1. 管理跟踪状态转换：Tentative → Active → Lost → Terminated/Rescued
2. 防止误报：要求连续多次命中才确认新目标
3. 处理信号丢失：允许短暂丢失后恢复，超时后终止
4. 支持人工干预：操作员可标记幸存者已获救

**状态机设计哲学：**
- **Tentative（试探）**：新检测，需要证据积累
- **Active（活跃）**：已确认，正在跟踪
- **Lost（丢失）**：信号丢失，保持预测等待重识别
- **Terminated（终止）**：确认丢失，不再跟踪
- **Rescued（已救援）**：人工确认，终端状态

---

## 功能点目的

### 1. TrackerConfig 配置结构

**可配置参数：**

| 参数 | 默认值 | 说明 |
|------|--------|------|
| birth_hits_required | 2 | Tentative→Active 所需连续命中次数 |
| max_active_misses | 3 | Active→Lost 允许的连续丢失帧数 |
| max_lost_age_secs | 30.0 | Lost 状态最大持续时间（重识别窗口） |
| reid_threshold | 0.35 | 指纹匹配阈值 |
| gate_mahalanobis_sq | 9.0 | 马氏距离门控（3σ） |
| obs_noise_var | 2.25 | 观测噪声方差（1.5m²） |
| process_noise_var | 0.01 | 过程噪声方差 |

**设计 rationale：**
- birth_hits_required=2：平衡响应速度与误报抑制
- max_active_misses=3：允许短暂遮挡（约1.5秒@2Hz）
- max_lost_age_secs=30：合理的重识别窗口，平衡内存与恢复机会

### 2. TrackState 枚举

**状态定义：**

```rust
pub enum TrackState {
    Tentative { hits: u32 },  // 新检测，hits记录连续命中次数
    Active,                    // 已确认，正常跟踪
    Lost { miss_count: u32, lost_since: Instant },  // 信号丢失
    Terminated,                // 终止，不再跟踪
    Rescued,                   // 已救援，终端状态
}
```

**状态转换图：**
```
                    ┌─────────────┐
                    │  Tentative  │◄──────┐
                    │  (hits=0)   │       │
                    └──────┬──────┘       │
                           │ hit()         │ miss()
                           ▼               │ (terminated)
                    ┌─────────────┐       │
              ┌────►│   Active    │───────┘
              │     └──────┬──────┘
              │ miss()×3   │ hit()
              │            ▼
              │     ┌─────────────┐
              └─────│    Lost     │
                    │ (miss_count,│
                    │  lost_since)│
                    └──────┬──────┘
              ┌───────────┼───────────┐
              │           │           │
         hit()      timeout(30s)   rescue()
              │           │           │
              ▼           ▼           ▼
        ┌─────────┐  ┌──────────┐  ┌────────┐
        │ Active  │  │Terminated│  │Rescued │
        └─────────┘  └──────────┘  └────────┘
```

### 3. TrackLifecycle 控制器

**核心方法：**

| 方法 | 触发条件 | 状态影响 |
|------|---------|---------|
| `hit()` | 观测匹配成功 | Tentative: hits++ → Active; Active: 重置miss; Lost→Active |
| `miss()` | 无匹配观测 | Tentative→Terminated; Active: miss++ → Lost; Lost: miss_count++ |
| `rescue()` | 人工标记 | 任何状态 → Rescued |
| `check_lost_expiry()` | 定时检查 | Lost → Terminated (超时) |

---

## 具体技术实现

### 关键数据结构

```rust
pub struct TrackLifecycle {
    state: TrackState,                    // 当前状态
    birth_hits_required: u32,             // 确认所需命中数
    max_active_misses: u32,               // 丢失阈值
    max_lost_age_secs: f64,               // 重识别窗口
    active_miss_count: u32,               // Active状态的连续miss计数
}

pub struct TrackerConfig {
    pub birth_hits_required: u32,         // 默认: 2
    pub max_active_misses: u32,           // 默认: 3
    pub max_lost_age_secs: f64,           // 默认: 30.0
    pub reid_threshold: f32,              // 默认: 0.35
    pub gate_mahalanobis_sq: f64,         // 默认: 9.0
    pub obs_noise_var: f64,               // 默认: 2.25
    pub process_noise_var: f64,           // 默认: 0.01
}
```

### 核心算法流程

**1. 命中处理（hit）：**
```rust
pub fn hit(&mut self) {
    match &self.state {
        TrackState::Tentative { hits } => {
            let new_hits = hits + 1;
            if new_hits >= self.birth_hits_required {
                self.state = TrackState::Active;
                self.active_miss_count = 0;
            } else {
                self.state = TrackState::Tentative { hits: new_hits };
            }
        }
        TrackState::Active => {
            self.active_miss_count = 0;  // 重置miss计数
        }
        TrackState::Lost { .. } => {
            self.state = TrackState::Active;
            self.active_miss_count = 0;
        }
        TrackState::Terminated | TrackState::Rescued => {
            // 终端状态无转换
        }
    }
}
```

**2. 丢失处理（miss）：**
```rust
pub fn miss(&mut self) {
    match &self.state {
        TrackState::Tentative { .. } => {
            self.state = TrackState::Terminated;  // 立即终止
        }
        TrackState::Active => {
            self.active_miss_count += 1;
            if self.active_miss_count >= self.max_active_misses {
                self.state = TrackState::Lost {
                    miss_count: 0,
                    lost_since: Instant::now(),
                };
            }
        }
        TrackState::Lost { miss_count, lost_since } => {
            let new_count = miss_count + 1;
            let since = *lost_since;
            self.state = TrackState::Lost {
                miss_count: new_count,
                lost_since: since,
            };
        }
        TrackState::Terminated | TrackState::Rescued => {
            // 终端状态无转换
        }
    }
}
```

**3. 超时检查：**
```rust
pub fn check_lost_expiry(&mut self, now: Instant, max_lost_age_secs: f64) {
    if let TrackState::Lost { lost_since, .. } = &self.state {
        let elapsed = now.duration_since(*lost_since).as_secs_f64();
        if elapsed > max_lost_age_secs {
            self.state = TrackState::Terminated;
        }
    }
}
```

### 状态查询方法

```rust
impl TrackLifecycle {
    pub fn is_active_or_tentative(&self) -> bool {
        matches!(self.state, TrackState::Active | TrackState::Tentative { .. })
    }
    
    pub fn is_lost(&self) -> bool {
        matches!(self.state, TrackState::Lost { .. })
    }
    
    pub fn is_terminal(&self) -> bool {
        matches!(self.state, TrackState::Terminated | TrackState::Rescued)
    }
    
    pub fn can_reidentify(&self, now: Instant, max_lost_age_secs: f64) -> bool {
        if let TrackState::Lost { lost_since, .. } = &self.state {
            let elapsed = now.duration_since(*lost_since).as_secs_f64();
            elapsed <= max_lost_age_secs
        } else {
            false
        }
    }
}
```

---

## 关键代码路径与文件引用

### 内部模块结构

```
lifecycle.rs
├── TrackerConfig
│   └── Default trait 实现
├── TrackState (enum)
│   ├── Tentative { hits }
│   ├── Active
│   ├── Lost { miss_count, lost_since }
│   ├── Terminated
│   └── Rescued
└── TrackLifecycle
    ├── new()              - 初始化
    ├── hit()              - 命中处理
    ├── miss()             - 丢失处理
    ├── rescue()           - 标记救援
    ├── check_lost_expiry() - 超时检查
    ├── state()            - 获取状态
    ├── is_active_or_tentative() - 状态查询
    ├── is_lost()          - 状态查询
    ├── is_terminal()      - 状态查询
    └── can_reidentify()   - 重识别资格
```

### 被调用方

主要在 `tracker.rs` 中使用：

```rust
// tracker.rs 中的使用

// 1. 创建新track时初始化lifecycle
let mut lifecycle = TrackLifecycle::new(config);
lifecycle.hit();  // 出生观测计为第一次命中

// 2. 匹配成功时调用hit
self.tracks[track_idx].lifecycle.hit();

// 3. 未匹配时调用miss，检测Active→Lost转换
let was_active = matches!(...lifecycle.state(), TrackState::Active);
self.tracks[track_idx].lifecycle.miss();
if was_active && self.tracks[track_idx].lifecycle.is_lost() {
    result.lost_track_ids.push(...);
}

// 4. 定时检查Lost超时
for track in &mut self.tracks {
    if track.lifecycle.is_lost() {
        track.lifecycle.check_lost_expiry(now, config.max_lost_age_secs);
    }
}

// 5. 过滤活跃track
let active_indices: Vec<usize> = self.tracks
    .iter()
    .enumerate()
    .filter(|(_, t)| t.lifecycle.is_active_or_tentative())
    .map(|(i, _)| i)
    .collect();

// 6. 人工标记救援
tracker.mark_rescued(&track_id);  // 内部调用 lifecycle.rescue()
```

---

## 依赖与外部交互

### 编译依赖

**Cargo.toml 依赖：**
- 标准库：`std::time::Instant`
- 无其他外部crate依赖

### 运行时数据流

```
tracker.update() 每帧调用
    │
    ├─► 对所有非终端track: kalman.predict()
    │
    ├─► 数据关联 (Mahalanobis gating)
    │
    ├─► 匹配成功: lifecycle.hit()
    │   ├─► Tentative → Active (达到birth_hits_required)
    │   └─► Lost → Active (重识别成功)
    │
    ├─► 未匹配: lifecycle.miss()
    │   ├─► Tentative → Terminated
    │   ├─► Active → Lost (达到max_active_misses)
    │   └─► Lost: miss_count++
    │
    ├─► 检查Lost超时: check_lost_expiry()
    │   └─► Lost → Terminated
    │
    └─► 清理: 移除 Terminated track (60秒后)
```

### 配置参数传递

```rust
// 配置从 SurvivorTracker 传递到 TrackLifecycle
SurvivorTracker::new(config: TrackerConfig)
    └── TrackLifecycle::new(&config)
        ├── birth_hits_required = config.birth_hits_required
        ├── max_active_misses = config.max_active_misses
        └── max_lost_age_secs = config.max_lost_age_secs
```

---

## 风险、边界与改进建议

### 已知风险

**1. 瞬时目标误报**
- **风险**：短暂的噪声或反射可能被检测为目标，即使birth_hits_required=2也可能产生误报
- **当前缓解**：需要连续2帧命中才确认
- **建议**：考虑增加时间维度（如2秒内完成2次命中）

**2. Lost状态内存累积**
- **风险**：大量Lost track在30秒内累积，消耗内存
- **当前缓解**：Terminated track在60秒后清理
- **潜在问题**：极端场景下（1000+ track）内存压力

**3. 状态转换竞态条件**
- **风险**：check_lost_expiry与hit同时调用可能导致状态不一致
- **当前缓解**：单线程执行模型避免竞态
- **注意**：多线程扩展时需要锁保护

### 边界条件

| 边界情况 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| birth_hits_required = 0 | 立即确认 | 配置错误导致大量误报 |
| birth_hits_required = 1 | 单帧确认 | 无去噪效果 |
| max_active_misses = 0 | 立即Lost | 每帧都触发Lost→Active抖动 |
| max_lost_age_secs = 0 | 立即终止 | 无重识别机会 |
| 时钟回拨 | lost_since在未来 | check_lost_expiry立即触发终止 |

### 改进建议

**1. 自适应确认阈值（高优先级）**
```rust
pub fn adaptive_birth_requirement(confidence: f64) -> u32 {
    // 高置信度检测可减少确认帧数
    if confidence > 0.9 { 1 }
    else if confidence > 0.7 { 2 }
    else { 3 }
}
```

**2. Lost状态分级（中优先级）**
```rust
pub enum TrackState {
    // ... 现有状态
    Lost {
        miss_count: u32,
        lost_since: Instant,
        confidence_level: LostConfidence,  // 新增
    },
}

pub enum LostConfidence {
    High,   // 刚丢失，高概率恢复
    Medium, // 已丢失一段时间
    Low,    // 即将超时
}
```

**3. 状态历史记录（中优先级）**
```rust
pub struct TrackLifecycle {
    // ... 现有字段
    state_history: Vec<(Instant, TrackState)>,  // 新增
}

pub fn state_transitions(&self) -> &[(Instant, TrackState)] {
    &self.state_history
}
```

**4. 配置验证（高优先级）**
```rust
impl TrackerConfig {
    pub fn validate(&self) -> Result<(), ConfigError> {
        if self.birth_hits_required == 0 {
            return Err(ConfigError::Invalid("birth_hits_required must be > 0"));
        }
        if self.max_active_misses == 0 {
            return Err(ConfigError::Invalid("max_active_misses must be > 0"));
        }
        // ... 其他验证
        Ok(())
    }
}
```

**5. 时钟回拨保护（中优先级）**
```rust
pub fn check_lost_expiry(&mut self, now: Instant, max_lost_age_secs: f64) {
    if let TrackState::Lost { lost_since, .. } = &self.state {
        // 检测时钟回拨
        if now < *lost_since {
            tracing::warn!("Clock moved backwards, resetting lost_since");
            // 处理回拨...
            return;
        }
        let elapsed = now.duration_since(*lost_since).as_secs_f64();
        if elapsed > max_lost_age_secs {
            self.state = TrackState::Terminated;
        }
    }
}
```

**6. 批量状态查询优化（低优先级）**
```rust
// 当前：每次查询遍历所有track
// 优化：维护按状态分组的索引
pub struct TrackPool {
    active: HashSet<TrackId>,
    tentative: HashSet<TrackId>,
    lost: HashSet<TrackId>,
    terminal: HashSet<TrackId>,
}
```

### 性能特征

| 操作 | 时间复杂度 | 空间复杂度 | 备注 |
|------|-----------|-----------|------|
| new | O(1) | O(1) | 简单初始化 |
| hit | O(1) | O(1) | 状态匹配+赋值 |
| miss | O(1) | O(1) | 状态匹配+赋值 |
| check_lost_expiry | O(1) | O(1) | 时间比较 |
| is_active_or_tentative | O(1) | O(1) | matches宏 |

**性能评估**：生命周期管理为轻量级状态机，性能开销可忽略。

### 测试覆盖分析

当前测试覆盖：
- ✅ Tentative确认流程
- ✅ Tentative立即终止
- ✅ Active→Lost转换
- ✅ Lost→Active恢复
- ✅ Lost超时终止
- ✅ 人工标记救援

建议增加：
- 配置边界值测试（0, 1, 极大值）
- 状态转换序列测试（Tentative→Active→Lost→Active→Lost→Terminated）
- 并发安全测试（多线程场景）
- 时钟回拨处理测试
