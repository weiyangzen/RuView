# bld_energy_audit.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`bld_energy_audit.rs` 是 ADR-041 Category 3: Smart Building 类别的能源审计模块，实现基于占用历史的 HVAC 和照明调度优化。该模块在 ESP32-S3 的 WASM3 解释器上运行，为建筑能源管理系统提供数据支持。

### 1.2 核心职责
- **占用直方图**: 构建 24 小时 × 7 天的占用统计
- **非工作时间检测**: 识别异常的后勤时间占用
- **利用率分析**: 计算整体和分时段利用率
- **调度建议**: 识别可关闭 HVAC/照明的时段

### 1.3 应用场景
| 场景 | 优化目标 |
|------|----------|
| 办公楼 | 夜间/周末 HVAC 关闭 |
| 零售店 | 营业时间外照明控制 |
| 学校 | 假期能源节约 |
| 医院 | 24/7 区域差异化管理 |

### 1.4 核心概念
- **HourBin**: 单小时占用统计单元
- **利用率**: 占用帧数 / 总帧数
- **非工作时间**: 22:00 - 06:00
- **使用阈值**: 占用率 > 10% 视为"使用"

---

## 2. 功能点目的

### 2.1 占用直方图
- **目的**: 记录长期占用模式
- **粒度**: 24 小时 × 7 天 = 168 个时间槽
- **统计**: 总帧数、占用帧数、人数总和

### 2.2 非工作时间警报
- **目的**: 检测异常的后勤时间占用
- **阈值**: 连续 600 帧（30 秒 @ 20Hz）占用
- **应用**: 安全警报或能源浪费提醒

### 2.3 利用率报告
- **目的**: 评估空间使用效率
- **周期**: 每 1200 帧（1 分钟 @ 20Hz）
- **指标**: 整体利用率 + 当前时段占用率

### 2.4 事件系统
| 事件 ID | 事件名称 | 触发条件 | 值含义 |
|---------|----------|----------|--------|
| 350 | SCHEDULE_SUMMARY | 每分钟 | 当前时段占用率 |
| 351 | AFTER_HOURS_ALERT | 非工作时间占用 30s+ | 当前小时 |
| 352 | UTILIZATION_RATE | 每分钟 | 整体利用率 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 小时统计单元
```rust
#[derive(Clone, Copy)]
struct HourBin {
    total_frames: u32,      // 总观察帧数
    occupied_frames: u32,   // 占用帧数
    person_sum: u32,        // 人数总和（用于平均人数）
}

impl HourBin {
    fn occupancy_rate(&self) -> f32 {
        if self.total_frames == 0 { return 0.0; }
        self.occupied_frames as f32 / self.total_frames as f32
    }
    
    fn avg_headcount(&self) -> f32 {
        if self.occupied_frames == 0 { return 0.0; }
        self.person_sum as f32 / self.occupied_frames as f32
    }
}
```

#### 3.1.2 能源审计器
```rust
pub struct EnergyAuditor {
    histogram: [[HourBin; HOURS_PER_DAY]; DAYS_PER_WEEK],  // 168 槽直方图
    current_hour: u8,      // 当前小时 (0-23)
    current_day: u8,       // 当前天 (0-6, 周一=0)
    hour_frames: u32,      // 当前小时已处理帧数
    after_hours_presence: u32,  // 非工作时间连续占用帧数
    frame_count: u32,      // 总帧数
    total_occupied_frames: u32,  // 总占用帧数
}
```

### 3.2 关键常量
```rust
const HOURS_PER_DAY: usize = 24;
const DAYS_PER_WEEK: usize = 7;
const FRAMES_PER_HOUR: u32 = 72000;    // 20 Hz * 3600 s
const SUMMARY_INTERVAL: u32 = 1200;    // 20 Hz * 60 s
const AFTER_HOURS_START: u8 = 22;      // 22:00
const AFTER_HOURS_END: u8 = 6;         // 06:00
const USED_THRESHOLD: f32 = 0.1;       // 10% 占用率阈值
const AFTER_HOURS_ALERT_FRAMES: u32 = 600;  // 30 秒
```

### 3.3 关键流程

#### 3.3.1 初始化
```rust
pub const fn new() -> Self {
    const BIN_INIT: HourBin = HourBin::new();
    const DAY_INIT: [HourBin; HOURS_PER_DAY] = [BIN_INIT; HOURS_PER_DAY];
    Self {
        histogram: [DAY_INIT; DAYS_PER_WEEK],
        current_hour: 8,   // 默认 8:00 AM
        current_day: 0,    // 周一
        hour_frames: 0,
        after_hours_presence: 0,
        frame_count: 0,
        total_occupied_frames: 0,
    }
}
```

#### 3.3.2 主处理流程
```rust
pub fn process_frame(&mut self, presence: i32, n_persons: i32) -> &[(i32, f32)] {
    self.frame_count += 1;
    self.hour_frames += 1;
    
    let is_present = presence > 0;
    let persons = if n_persons > 0 { n_persons as u32 } else { 0 };
    
    // 1. 更新直方图
    let d = self.current_day as usize;
    let h = self.current_hour as usize;
    self.histogram[d][h].total_frames += 1;
    if is_present {
        self.histogram[d][h].occupied_frames += 1;
        self.histogram[d][h].person_sum += persons;
        self.total_occupied_frames += 1;
    }
    
    // 2. 小时切换
    if self.hour_frames >= FRAMES_PER_HOUR {
        self.hour_frames = 0;
        self.current_hour += 1;
        if self.current_hour >= HOURS_PER_DAY as u8 {
            self.current_hour = 0;
            self.current_day = (self.current_day + 1) % DAYS_PER_WEEK as u8;
        }
    }
    
    // 3. 非工作时间检测
    let is_after_hours = self.is_after_hours(self.current_hour);
    if is_present && is_after_hours {
        self.after_hours_presence += 1;
    } else {
        self.after_hours_presence = 0;
    }
    
    // 4. 构建事件
    // - AFTER_HOURS_ALERT (如果连续占用超阈值)
    // - SCHEDULE_SUMMARY (每分钟)
    // - UTILIZATION_RATE (每分钟)
}
```

#### 3.3.3 非工作时间判断
```rust
fn is_after_hours(&self, hour: u8) -> bool {
    if AFTER_HOURS_START > AFTER_HOURS_END {
        // 跨午夜 (22-06)
        hour >= AFTER_HOURS_START || hour < AFTER_HOURS_END
    } else {
        // 不跨午夜
        hour >= AFTER_HOURS_START && hour < AFTER_HOURS_END
    }
}
```

#### 3.3.4 利用率计算
```rust
pub fn utilization_rate(&self) -> f32 {
    if self.frame_count == 0 { return 0.0; }
    self.total_occupied_frames as f32 / self.frame_count as f32
}
```

### 3.4 算法详解

#### 3.4.1 时间模拟
模块内部维护虚拟时间：
- **帧率假设**: 20 Hz (50ms/帧)
- **小时切换**: 72000 帧 = 1 小时
- **天切换**: 24 小时后

实际部署时，时间应从 host 获取：
```rust
pub fn set_time(&mut self, day: u8, hour: u8) {
    self.current_day = day % DAYS_PER_WEEK as u8;
    self.current_hour = hour % HOURS_PER_DAY as u8;
    self.hour_frames = 0;
}
```

#### 3.4.2 占用率计算
```
occupancy_rate = occupied_frames / total_frames

示例:
- 100 帧中 50 帧占用 → 0.5 (50%)
- 无数据 → 0.0
```

#### 3.4.3 平均人数计算
```
avg_headcount = person_sum / occupied_frames

示例:
- 50 占用帧，共 150 人·帧 → 3.0 人/占用时段
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── src/
│   ├── bld_energy_audit.rs       # 本模块
│   ├── bld_elevator_count.rs     # 相关楼宇模块
│   ├── bld_hvac_presence.rs      # 相关楼宇模块
│   ├── lib.rs                     # 模块导出和事件定义
│   └── ...
└── tests/
    └── ...                        # 内联测试
```

### 4.2 关键代码路径

#### 4.2.1 初始化路径
```rust
// bld_energy_audit.rs:97-109
pub const fn new() -> Self {
    const BIN_INIT: HourBin = HourBin::new();
    const DAY_INIT: [HourBin; HOURS_PER_DAY] = [BIN_INIT; HOURS_PER_DAY];
    Self {
        histogram: [DAY_INIT; DAYS_PER_WEEK],
        current_hour: 8,
        current_day: 0,
        hour_frames: 0,
        after_hours_presence: 0,
        frame_count: 0,
        total_occupied_frames: 0,
    }
}
```

#### 4.2.2 主处理路径
```rust
// bld_energy_audit.rs:124-197
pub fn process_frame(&mut self, presence: i32, n_persons: i32) -> &[(i32, f32)]
```

#### 4.2.3 在 lib.rs 中的事件定义
```rust
// lib.rs:278-281
pub const SCHEDULE_SUMMARY: i32 = 350;
pub const AFTER_HOURS_ALERT: i32 = 351;
pub const UTILIZATION_RATE: i32 = 352;
```

### 4.3 测试覆盖
```rust
// bld_energy_audit.rs:256-390
#[cfg(test)]
mod tests {
    #[test]
    fn test_energy_audit_init() { ... }
    #[test]
    fn test_occupancy_recording() { ... }
    #[test]
    fn test_partial_occupancy() { ... }
    #[test]
    fn test_after_hours_alert() { ... }
    #[test]
    fn test_no_after_hours_alert_during_business() { ... }
    #[test]
    fn test_unoccupied_hours() { ... }
    #[test]
    fn test_periodic_summary_emission() { ... }
    #[test]
    fn test_utilization_rate() { ... }
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| 无 | 纯 Rust 实现 | - |

### 5.2 宿主 API 交互
```rust
// Host API 使用 (文档说明)
// csi_get_presence()    → presence
// csi_get_n_persons()   → n_persons
// csi_get_timestamp()   → 用于 set_time()
```

### 5.3 与其他模块关系
```
bld_energy_audit.rs
├── 输入: presence, n_persons
├── 相关: bld_elevator_count.rs (同属 Smart Building)
├── 相关: bld_hvac_presence.rs (同属 Smart Building)
└── 输出: 350-352 系列事件
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 静态可变事件缓冲区
```rust
static mut EVENTS: [(i32, f32); 3] = [(0, 0.0); 3];
```
- **风险**: 使用 `unsafe` 和 `static mut`
- **缓解**: 单线程 WASM 环境相对安全

#### 6.1.2 时间同步
- **风险**: 内部模拟时间可能与真实时间不同步
- **影响**: 直方图时间偏移
- **缓解**: 定期调用 `set_time()` 同步

#### 6.1.3 内存占用
- **风险**: 168 个 HourBin × 12 字节 ≈ 2KB
- **影响**: 嵌入式环境内存压力
- **缓解**: 考虑压缩或稀疏存储

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| frame_count = 0 | utilization_rate = 0 |
| total_frames = 0 | occupancy_rate = 0 |
| occupied_frames = 0 | avg_headcount = 0 |
| 跨午夜时段 | is_after_hours 正确处理 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **持久化存储**: 将直方图保存到 Flash
2. **趋势分析**: 检测占用模式变化
3. **预测调度**: 基于历史预测未来占用

#### 6.3.2 长期改进
1. **机器学习**: 异常检测和模式识别
2. **多区域聚合**: 建筑级能源优化
3. **外部数据**: 结合天气、日历等

#### 6.3.3 代码优化
```rust
// 建议: 压缩存储
pub struct CompressedHourBin {
    occupied_ratio: u8,  // 0-255 映射到 0-1
    avg_persons: u8,     // 压缩表示
}

// 建议: 稀疏表示
pub struct SparseHistogram {
    bins: BTreeMap<(u8, u8), HourBin>,  // 仅存储非零槽
}
```

### 6.4 性能特征
- **时间复杂度**: O(1) 每帧
- **空间复杂度**: O(HOURS × DAYS) ≈ 2KB
- **事件频率**: 每分钟 2-3 个事件
- **计算开销**: 极小（整数运算为主）

### 6.5 数据分析应用

#### 6.5.1 HVAC 调度优化
```rust
// 识别可关闭 HVAC 的时段
pub fn hvac_shutdown_candidates(&self) -> Vec<(u8, u8)> {
    let mut candidates = vec![];
    for d in 0..DAYS_PER_WEEK {
        for h in 0..HOURS_PER_DAY {
            if self.histogram[d][h].occupancy_rate() < USED_THRESHOLD {
                candidates.push((d as u8, h as u8));
            }
        }
    }
    candidates
}
```

#### 6.5.2 空间利用率报告
```
利用率 = 总占用帧 / 总帧

示例:
- 办公楼: 工作日 9-18 点 80%，其他 5%
- 利用率 = ~30%
- 优化潜力: 夜间/周末 HVAC 关闭可节能 40%
```

#### 6.5.3 异常检测
```rust
// 检测与历史模式不符的占用
pub fn is_anomalous(&self, day: usize, hour: usize) -> bool {
    let current = self.histogram[day][hour].occupancy_rate();
    let historical_avg = self.historical_avg(day, hour);
    (current - historical_avg).abs() > 0.3  // 30% 差异阈值
}
```

---

## 7. 参考文档

- [ADR-041] Smart Building Module Specification
- Energy Management in Buildings (Kreider & Rabl)
- Building Automation Systems (Merz et al.)
- ESP32-S3 Technical Reference Manual
