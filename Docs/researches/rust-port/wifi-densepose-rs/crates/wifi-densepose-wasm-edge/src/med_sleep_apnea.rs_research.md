# med_sleep_apnea.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
本模块是 **ADR-041 Category 1 Medical** 类别的基础组件，专门用于检测阻塞性和中枢性睡眠呼吸暂停。作为 WiFi-DensePose WASM Edge 子系统的一部分，它通过监测呼吸 BPM (Breaths Per Minute) 实现无接触式睡眠呼吸障碍筛查。

### 1.2 应用场景
- **居家睡眠监测**: 疑似睡眠呼吸暂停患者的初筛
- **长期睡眠健康跟踪**: 持续监测呼吸模式变化
- **治疗效果评估**: CPAP 治疗前后的呼吸改善评估
- **高危人群监测**: 肥胖、高血压、心衰患者的预防性监测

### 1.3 核心职责
1. 检测呼吸暂停发作：呼吸 < 4 BPM 持续超过10秒
2. 跟踪发作开始和结束事件
3. 计算 AHI (Apnea-Hypopnea Index) - 每小时发作次数
4. 管理发作记录环形缓冲区
5. 仅在受试者存在时进行监测

---

## 2. 功能点目的

### 2.1 检测事件类型

| 事件ID | 事件名称 | 触发条件 | 临床意义 |
|--------|----------|----------|----------|
| 100 | APNEA_START | 呼吸 < 4 BPM 持续10秒 | 呼吸暂停发作开始 |
| 101 | APNEA_END | 呼吸恢复 | 呼吸暂停发作结束，报告持续时间 |
| 102 | AHI_UPDATE | 每5分钟 | 呼吸暂停低通气指数更新 |

### 2.2 AHI 严重程度分级

| AHI 范围 | 严重程度 | 临床建议 |
|----------|----------|----------|
| < 5 | 正常 | 无需治疗 |
| 5-15 | 轻度 | 可能需治疗 |
| 15-30 | 中度 | 建议治疗 |
| > 30 | 重度 | 必须治疗 |

### 2.3 设计约束
- **预算**: L (< 2ms) - 每帧处理时间必须小于2毫秒
- **频率**: ~1 Hz - 与主机定时器同步
- **内存**: 使用固定大小的发作记录缓冲区 (256条)
- **兼容性**: 支持 `no_std` 环境，可在 WASM 中运行

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
#[derive(Clone, Copy)]
struct ApneaEpisode {
    start_sec: u32,      // 发作开始时间 (秒)
    duration_sec: u32,   // 发作持续时间 (秒)
}

pub struct SleepApneaDetector {
    low_breath_secs: u32,                    // 低呼吸连续秒数
    in_apnea: bool,                          // 是否处于发作中
    current_start: u32,                      // 当前发作开始时间戳
    episodes: [ApneaEpisode; MAX_EPISODES],  // 发作记录环形缓冲区
    episode_count: usize,                    // 已记录发作数
    monitoring_secs: u32,                    // 总监测秒数 (存在时)
    timer_count: u32,                        // 总计时器计数
    last_ahi: f32,                           // 上次计算的 AHI
}
```

### 3.2 关键常量定义

```rust
const APNEA_BPM_THRESH: f32 = 4.0;          // 呼吸暂停阈值 (BPM)
const APNEA_ONSET_SECS: u32 = 10;           // 发作确认秒数
const AHI_REPORT_INTERVAL: u32 = 300;       // AHI报告间隔 (5分钟)
const MAX_EPISODES: usize = 256;            // 最大记录发作数
const PRESENCE_ACTIVE: i32 = 1;             // 存在激活标志
```

### 3.3 核心处理流程

#### 3.3.1 主处理函数 `process_frame`

```rust
pub fn process_frame(
    &mut self,
    breathing_bpm: f32,      // 当前呼吸率
    presence: i32,           // 存在标志
    _variance: f32,          // 方差 (保留)
) -> &[(i32, f32)]
```

处理流程：
1. **计时器递增** - `timer_count` 跟踪总时间
2. **存在检查** - 无存在时处理进行中的发作
3. **NaN检查** - 使用 `x != x` 技巧检测 NaN
4. **监测时间更新** - 存在时递增 `monitoring_secs`
5. **呼吸暂停检测** - 检查呼吸率是否低于阈值
6. **AHI定期报告** - 每5分钟计算并报告 AHI

#### 3.3.2 呼吸暂停检测逻辑

```rust
if breathing_bpm < APNEA_BPM_THRESH {
    self.low_breath_secs += 1;

    if !self.in_apnea && self.low_breath_secs >= APNEA_ONSET_SECS {
        // 发作开始 - 回溯到呼吸首次下降时
        self.in_apnea = true;
        self.current_start = self.timer_count.saturating_sub(self.low_breath_secs);
        EVENTS[n] = (EVENT_APNEA_START, breathing_bpm);
        n += 1;
    }
} else {
    // 呼吸恢复
    if self.in_apnea {
        let dur = self.timer_count.saturating_sub(self.current_start);
        self.record_episode(self.current_start, dur);
        self.in_apnea = false;
        EVENTS[n] = (EVENT_APNEA_END, dur as f32);
        n += 1;
    }
    self.low_breath_secs = 0;
}
```

**关键设计**:
- 使用 `saturating_sub` 防止下溢
- 回溯发作开始时间以获得准确持续时间
- 需要连续10秒低呼吸才确认发作 (防抖)

#### 3.3.3 发作记录

```rust
fn record_episode(&mut self, start: u32, duration: u32) {
    if self.episode_count < MAX_EPISODES {
        self.episodes[self.episode_count] = ApneaEpisode {
            start_sec: start,
            duration_sec: duration,
        };
        self.episode_count += 1;
    }
}
```

**缓冲区管理**:
- 固定大小 256 条记录
- 满后不再记录新发作 (饱和处理)
- 适合整夜睡眠监测 (典型发作数 < 100)

#### 3.3.4 AHI 计算

```rust
if self.timer_count % AHI_REPORT_INTERVAL == 0 && self.monitoring_secs > 0 && n < 4 {
    let hours = self.monitoring_secs as f32 / 3600.0;
    self.last_ahi = if hours > 0.001 {
        self.episode_count as f32 / hours
    } else {
        0.0
    };
    EVENTS[n] = (EVENT_AHI_UPDATE, self.last_ahi);
    n += 1;
}
```

**AHI 公式**:
```
AHI = 发作次数 / 监测小时数
```

#### 3.3.5 存在丢失处理

```rust
if presence < PRESENCE_ACTIVE {
    // 如果发作期间受试者离开，结束发作
    if self.in_apnea {
        let dur = self.timer_count.saturating_sub(self.current_start);
        self.record_episode(self.current_start, dur);
        self.in_apnea = false;
        self.low_breath_secs = 0;
        EVENTS[n] = (EVENT_APNEA_END, dur as f32);
        n += 1;
    }
    self.low_breath_secs = 0;
    return &EVENTS[..n];
}
```

**设计考虑**: 受试者离开床时结束进行中的发作，避免记录虚假长发作。

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_sleep_apnea.rs
```

### 4.2 模块导出
在 `lib.rs` 中导出：
```rust
// Category 1: Medical & Health (ADR-041, event IDs 100-199)
pub mod med_sleep_apnea;  // 本模块
pub mod med_cardiac_arrhythmia;
pub mod med_respiratory_distress;
pub mod med_gait_analysis;
pub mod med_seizure_detect;
```

### 4.3 关键函数路径

| 函数 | 行号 | 描述 |
|------|------|------|
| `SleepApneaDetector::new` | 82-94 | 构造函数 |
| `process_frame` | 99-171 | 主处理函数 |
| `record_episode` | 173-181 | 发作记录 |
| `ahi` | 184-186 | AHI getter |
| `episode_count` | 189-191 | 发作计数 getter |
| `monitoring_seconds` | 194-196 | 监测时间 getter |
| `in_apnea` | 199-201 | 发作状态 getter |

### 4.4 测试覆盖

测试模块位于文件底部 (行206-330)：
- `test_init` - 初始化测试
- `test_normal_breathing_no_apnea` - 正常呼吸无发作
- `test_apnea_onset_and_end` - 发作起始和结束
- `test_no_monitoring_without_presence` - 无存在不监测
- `test_ahi_update_emitted` - AHI更新输出
- `test_multiple_episodes` - 多次发作记录
- `test_apnea_ends_on_presence_lost` - 存在丢失时结束发作

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```rust
#[cfg(not(feature = "std"))]
use libm::fabsf;  // no_std 绝对值 (测试中可能使用)
```

### 5.2 主机 API 输入

- `breathing_bpm: f32` - 当前呼吸率 (来自主机 CSI 管道)
- `presence: i32` - 存在标志 (受试者是否在监测区域)
- `_variance: f32` - 方差 (保留用于未来扩展)

### 5.3 事件输出

返回事件元组数组 `&[(i32, f32)]`：
- `EVENT_APNEA_START` (100) - 发作开始时的呼吸 BPM
- `EVENT_APNEA_END` (101) - 发作持续时间 (秒)
- `EVENT_AHI_UPDATE` (102) - 当前 AHI 值

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 低通气未检测
**问题**: 当前仅检测呼吸暂停 (Apnea)，不检测低通气 (Hypopnea)。
**影响**: AHI 计算可能偏低。
**缓解**: 结合 `med_respiratory_distress.rs` 模块的方差分析。

#### 6.1.2 发作类型不区分
**问题**: 不区分阻塞性 (OSA) 和中枢性 (CSA) 呼吸暂停。
**影响**: 无法指导治疗选择。
**缓解**: 未来可结合呼吸努力度信号区分。

#### 6.1.3 缓冲区饱和
**问题**: 256 条记录上限，极端情况下可能溢出。
**影响**: 长监测会话可能丢失早期发作记录。
**缓解**: 使用循环缓冲区覆盖旧记录。

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| `presence < 1` | 结束进行中的发作，不监测 |
| `breathing_bpm` 为 NaN | 跳过检测 |
| `episode_count >= MAX_EPISODES` | 不再记录新发作 |
| `monitoring_secs == 0` | AHI 计算返回 0 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **低通气检测**: 添加呼吸率 4-10 BPM 且方差降低的检测
2. **发作持续时间分级**: 区分短 (<20s)、中 (20-40s)、长 (>40s) 发作
3. **循环缓冲区**: 改为覆盖旧记录而非饱和停止

#### 6.3.2 中期改进
1. **呼吸暂停类型分类**: 使用 CSI 相位信息区分 OSA/CSA
2. **睡眠分期集成**: 结合睡眠阶段计算分期特异性 AHI
3. **体位检测**: 记录发作时的体位 (仰卧/侧卧)

#### 6.3.3 长期改进
1. **血氧估计**: 结合呼吸模式估计血氧下降
2. **心律失常关联**: 检测呼吸暂停相关的心律失常
3. **预测性分析**: 识别发作前呼吸模式变化

### 6.4 临床验证建议

1. **多导睡眠图 (PSG) 对比**: 使用金标准验证 AHI 准确性
2. **敏感性/特异性分析**: 针对各严重程度分级进行 ROC 分析
3. **多夜监测**: 验证夜间间一致性
4. **人群验证**: 在不同年龄、BMI、疾病状态人群中验证

---

## 7. 相关文档与参考

- ADR-040: WASM Edge 架构决策记录
- ADR-041: 医疗模块分类与事件ID分配
- `lib.rs`: 模块集成和主机 API 定义
- `med_respiratory_distress.rs`: 相关呼吸监测模块
- `med_cardiac_arrhythmia.rs`: 相关医疗模块

### 7.1 医学参考
- 呼吸暂停定义: 呼吸气流停止 ≥ 10 秒
- AHI 计算: (呼吸暂停次数 + 低通气次数) / 总睡眠小时数
- 阻塞性睡眠呼吸暂停 (OSA): 最常见类型，上气道阻塞
- 中枢性睡眠呼吸暂停 (CSA): 呼吸驱动缺失
