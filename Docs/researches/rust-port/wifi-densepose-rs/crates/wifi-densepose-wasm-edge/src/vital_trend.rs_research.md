# vital_trend.rs 深度研究文档

## 场景与职责

`vital_trend.rs` 是 WiFi-DensePose WASM Edge 模块的 **核心医疗监测组件**（ADR-041 Phase 1），实现了生命体征趋势分析功能。该模块专为 ESP32-S3 等边缘设备的 WASM 运行时环境优化，支持实时监测呼吸率和心率的变化趋势。

### 核心职责
1. **生命体征监测**：持续跟踪呼吸率（BPM）和心率（BPM）
2. **临床异常检测**：识别 Bradypnea、Tachypnea、Bradycardia、Tachycardia、Apnea 等异常状态
3. **趋势分析**：计算 5 分钟窗口内的生命体征变化趋势
4. **周期性报告**：每分钟输出平均生命体征值

### 应用场景
- 老年人居家健康监测
- 睡眠呼吸暂停检测
- 术后恢复监护
- 慢性病患者的长期趋势跟踪

---

## 功能点目的

### 1. 临床阈值监测

| 异常类型 | 阈值条件 | 临床意义 |
|----------|----------|----------|
| Bradypnea（呼吸过缓） | breathing < 12 BPM | 可能提示药物过量、脑损伤 |
| Tachypnea（呼吸过速） | breathing > 25 BPM | 可能提示缺氧、发热、焦虑 |
| Bradycardia（心动过缓） | heart rate < 50 BPM | 可能提示运动员心脏、传导阻滞 |
| Tachycardia（心动过速） | heart rate > 120 BPM | 可能提示感染、贫血、心律失常 |
| Apnea（呼吸暂停） | breathing ≈ 0 BPM for > 20s | 睡眠呼吸暂停综合征 |

### 2. 去抖动机制（Debounce）
- **目的**：避免瞬态波动导致的误报
- **机制**：连续 5 次采样异常才触发告警
- **实现**：使用 saturating_add 防止计数器溢出

### 3. 趋势计算
- **方法**：四分位差分法
- **计算**：`(last_quarter_mean - first_quarter_mean) / window`
- **意义**：正值表示生命体征上升，负值表示下降

### 4. 事件输出系统
| Event ID | 名称 | 含义 |
|---------|------|------|
| 100 | VITAL_TREND | 通用生命体征趋势 |
| 101 | BRADYPNEA | 呼吸过缓告警 |
| 102 | TACHYPNEA | 呼吸过速告警 |
| 103 | BRADYCARDIA | 心动过缓告警 |
| 104 | TACHYCARDIA | 心动过速告警 |
| 105 | APNEA | 呼吸暂停告警 |
| 110 | BREATHING_AVG | 1 分钟平均呼吸率 |
| 111 | HEARTRATE_AVG | 1 分钟平均心率 |

---

## 具体技术实现

### 关键数据结构

```rust
// 生命体征历史缓冲区
struct VitalHistory {
    values: [f32; MAX_HISTORY],  // 300 个样本（5 分钟 @ 1Hz）
    len: usize,                  // 当前长度
    idx: usize,                  // 写入位置
}

impl VitalHistory {
    fn push(&mut self, val: f32) { ... }
    fn mean_last(&self, n: usize) -> f32 { ... }
    fn trend(&self, n: usize) -> f32 { ... }
}

// 生命体征趋势分析器
pub struct VitalTrendAnalyzer {
    breathing: VitalHistory,          // 呼吸率历史
    heartrate: VitalHistory,          // 心率历史
    bradypnea_count: u8,              // 呼吸过缓连续计数
    tachypnea_count: u8,              // 呼吸过速连续计数
    bradycardia_count: u8,            // 心动过缓连续计数
    tachycardia_count: u8,            // 心动过速连续计数
    apnea_counter: u32,               // 呼吸暂停连续秒数
    timer_count: u32,                 // 定时器计数
}
```

### 核心算法

#### 1. 定时器处理流程
```rust
pub fn on_timer(&mut self, breathing_bpm: f32, heartrate_bpm: f32) -> &[(i32, f32)] {
    self.timer_count += 1;
    self.breathing.push(breathing_bpm);
    self.heartrate.push(heartrate_bpm);
    
    // ── Apnea 检测（最高优先级）────────────────────────
    if breathing_bpm < 1.0 {
        self.apnea_counter += 1;
        if self.apnea_counter >= APNEA_SECONDS {  // 20 秒
            emit(EVENT_APNEA, self.apnea_counter as f32);
        }
    } else {
        self.apnea_counter = 0;
    }
    
    // ── Bradypnea 检测 ────────────────────────────────
    if breathing_bpm > 0.0 && breathing_bpm < BRADYPNEA_THRESH {  // < 12
        self.bradypnea_count = self.bradypnea_count.saturating_add(1);
        if self.bradypnea_count >= ALERT_DEBOUNCE {  // 5 次
            emit(EVENT_BRADYPNEA, breathing_bpm);
        }
    } else {
        self.bradypnea_count = 0;
    }
    
    // ── Tachypnea 检测 ────────────────────────────────
    if breathing_bpm > TACHYPNEA_THRESH {  // > 25
        self.tachypnea_count = self.tachypnea_count.saturating_add(1);
        if self.tachypnea_count >= ALERT_DEBOUNCE {
            emit(EVENT_TACHYPNEA, breathing_bpm);
        }
    } else {
        self.tachypnea_count = 0;
    }
    
    // ── Bradycardia 检测 ─────────────────────────────
    if heartrate_bpm > 0.0 && heartrate_bpm < BRADYCARDIA_THRESH {  // < 50
        self.bradycardia_count = self.bradycardia_count.saturating_add(1);
        if self.bradycardia_count >= ALERT_DEBOUNCE {
            emit(EVENT_BRADYCARDIA, heartrate_bpm);
        }
    } else {
        self.bradycardia_count = 0;
    }
    
    // ── Tachycardia 检测 ─────────────────────────────
    if heartrate_bpm > TACHYCARDIA_THRESH {  // > 120
        self.tachycardia_count = self.tachycardia_count.saturating_add(1);
        if self.tachycardia_count >= ALERT_DEBOUNCE {
            emit(EVENT_TACHYCARDIA, heartrate_bpm);
        }
    } else {
        self.tachycardia_count = 0;
    }
    
    // ── 周期性平均值报告 ─────────────────────────────
    if self.timer_count % 60 == 0 && self.breathing.len >= WINDOW_1M {
        let br_avg = self.breathing.mean_last(WINDOW_1M);
        let hr_avg = self.heartrate.mean_last(WINDOW_1M);
        emit(EVENT_BREATHING_AVG, br_avg);
        emit(EVENT_HEARTRATE_AVG, hr_avg);
    }
    
    &EVENTS[..n]
}
```

#### 2. 趋势计算算法
```rust
fn trend(&self, n: usize) -> f32 {
    let count = n.min(self.len);
    if count < 4 {
        return 0.0;
    }
    
    // 四分位差分法
    let quarter = count / 4;
    let mut first_sum = 0.0f32;
    let mut last_sum = 0.0f32;
    
    // 前四分之一均值
    for i in 0..quarter {
        let ri = (self.idx + MAX_HISTORY - count + i) % MAX_HISTORY;
        first_sum += self.values[ri];
    }
    
    // 后四分之一均值
    for i in (count - quarter)..count {
        let ri = (self.idx + MAX_HISTORY - count + i) % MAX_HISTORY;
        last_sum += self.values[ri];
    }
    
    let first_mean = first_sum / quarter as f32;
    let last_mean = last_sum / quarter as f32;
    
    // 归一化趋势值
    (last_mean - first_mean) / count as f32
}
```

#### 3. 滑动窗口均值
```rust
fn mean_last(&self, n: usize) -> f32 {
    let count = n.min(self.len);
    if count == 0 {
        return 0.0;
    }
    
    let mut sum = 0.0f32;
    for i in 0..count {
        // 计算环形缓冲区索引
        let ri = (self.idx + MAX_HISTORY - count + i) % MAX_HISTORY;
        sum += self.values[ri];
    }
    
    sum / count as f32
}
```

---

## 关键代码路径与文件引用

### 本文件关键路径
| 行号 | 函数/结构 | 功能 |
|------|----------|------|
| 14-29 | 常量定义 | 窗口大小、临床阈值 |
| 41-136 | VitalHistory | 历史数据缓冲区 |
| 138-151 | VitalTrendAnalyzer | 主结构体定义 |
| 153-165 | new() | 构造函数 |
| 167-262 | on_timer() | 定时器主循环（核心逻辑） |
| 264-272 | 查询方法 | breathing_avg_1m, breathing_trend_5m |
| 275-347 | 单元测试 | 7 个测试用例 |

### 依赖文件
| 文件 | 关系 | 说明 |
|------|------|------|
| `lib.rs` | 被调用 | 模块导出，事件类型注册（100-111） |
| `tmp_temporal_logic_guard.rs` | 下游消费者 | 使用心率阈值（Rule 6: > 150 BPM） |
| `med_sleep_apnea.rs` | 下游消费者 | 可能复用 Apnea 检测逻辑 |
| `med_respiratory_distress.rs` | 下游消费者 | 复用呼吸异常检测 |
| `med_cardiac_arrhythmia.rs` | 下游消费者 | 复用心率异常检测 |

### 调用关系图
```
ESP32 Firmware (WASM3 Runtime)
    │
    ▼
host_get_bpm_breathing() / host_get_bpm_heartrate()  [FFI Import]
    │
    ▼
lib.rs::on_timer()  [1 Hz]
    │
    ▼
VitalTrendAnalyzer::on_timer(breathing_bpm, heartrate_bpm)
    ├── Apnea 检测（最高优先级）
    ├── Bradypnea / Tachypnea 检测
    ├── Bradycardia / Tachycardia 检测
    └── 周期性平均值报告
    │
    ▼
host_emit_event()  [FFI Export]
    │
    ▼
其他模块（如 tmp_temporal_logic_guard）
    └── 使用心率数据进行 LTL 规则检查
```

---

## 依赖与外部交互

### 外部依赖
- **无外部 crate 依赖**：纯 Rust 核心实现，纯算术运算

### FFI 接口（由宿主提供）
- **输入**：
  - `csi_get_bpm_breathing() -> f32`：呼吸率（次/分钟）
  - `csi_get_bpm_heartrate() -> f32`：心率（次/分钟）
- **输出**：`csi_emit_event(event_type: i32, value: f32)`

### 模块间交互
- **下游消费者**：
  - `tmp_temporal_logic_guard.rs`：使用心率数据进行 Rule 6 检查（> 150 BPM）
  - `med_*.rs` 系列模块：可能复用或扩展本模块的检测逻辑

---

## 风险、边界与改进建议

### 已知风险

1. **Apnea 检测敏感性**
   - 当前阈值：breathing_bpm < 1.0
   - 风险：CSI 信号噪声可能导致假阴性
   - 建议：添加信号质量检查

2. **阈值固定**
   - 所有临床阈值在编译期固定
   - 风险：不同人群（儿童、运动员）需要不同阈值
   - 建议：支持运行时配置

3. **去抖动计数器溢出**
   - 使用 saturating_add 防止溢出
   - 风险：长时间异常后恢复正常，计数器归零延迟

4. **趋势计算精度**
   - 使用简单四分位差分法
   - 风险：对非线性趋势不敏感

5. **无信号质量评估**
   - 当前无条件接受输入值
   - 风险：低质量信号导致误报

### 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| breathing = 0 | Apnea 计数++ | 视为无呼吸 |
| breathing < 0 | 按异常处理 | 非法输入 |
| heartrate = 0 | 跳过心动过缓检测 | 视为无数据 |
| 历史不足 | mean_last 返回部分均值 |  graceful degradation |
| 事件缓冲区满 | 静默丢弃 | n < 7/8 检查 |
| 连续异常 > 255 | saturating_add | 计数器不溢出 |

### 改进建议

1. **自适应阈值**
   ```rust
   // 建议：根据用户基线自动调整
   struct AdaptiveThresholds {
       baseline_breathing: Ema,
       baseline_heartrate: Ema,
       bradypnea_thresh: f32,  // baseline * 0.75
       tachypnea_thresh: f32,  // baseline * 1.25
   }
   ```

2. **信号质量加权**
   ```rust
   // 建议：根据 CSI 相干性加权平均
   pub fn on_timer(&mut self, breathing: f32, hr: f32, coherence: f32) {
       let weight = coherence.max(0.1);
       self.breathing.push_weighted(breathing, weight);
   }
   ```

3. **多级 Apnea 检测**
   ```rust
   // 建议：区分可疑暂停和确认暂停
   if breathing < 0.5 { self.apnea_suspicious += 1; }
   if breathing < 0.1 { self.apnea_confirmed += 1; }
   ```

4. **趋势预测**
   ```rust
   // 建议：基于趋势预测未来异常
   pub fn predict_alert(&self, seconds_ahead: u32) -> Option<AlertType> {
       let trend = self.breathing_trend_5m();
       let predicted = self.breathing_avg_1m() + trend * seconds_ahead as f32;
       if predicted < BRADYPNEA_THRESH { Some(AlertType::Bradypnea) }
       else { None }
   }
   ```

5. **事件优先级**
   ```rust
   // 建议：Apnea 事件应优先传输
   // 在事件数组中确保 Apnea 排在最前
   ```

6. **长期趋势存储**
   - 当前仅保留 5 分钟历史
   - 建议：添加小时级、天级聚合统计

### 性能特征

| 指标 | 数值 | 说明 |
|------|------|------|
| 定时器处理延迟 | ~5μs | 简单条件判断 |
| 内存占用 | ~2.5KB | 结构体大小 |
| 计算复杂度 | O(1) | 固定操作数 |
| 事件频率 | 最大 8 事件/分钟 | 所有异常同时触发 |

---

## 附录：事件 ID 注册表

```rust
// lib.rs 行 213-219
pub const VITAL_TREND: i32 = 100;
pub const BRADYPNEA: i32 = 101;
pub const TACHYPNEA: i32 = 102;
pub const BRADYCARDIA: i32 = 103;
pub const TACHYCARDIA: i32 = 104;
pub const APNEA: i32 = 105;
pub const BREATHING_AVG: i32 = 110;
pub const HEARTRATE_AVG: i32 = 111;
```

## 附录：常量配置

| 常量 | 值 | 说明 |
|------|-----|------|
| WINDOW_1M | 60 | 1 分钟窗口（@ 1Hz） |
| WINDOW_5M | 300 | 5 分钟窗口（@ 1Hz） |
| MAX_HISTORY | 300 | 最大历史深度 |
| BRADYPNEA_THRESH | 12.0 | 呼吸过缓阈值（BPM） |
| TACHYPNEA_THRESH | 25.0 | 呼吸过速阈值（BPM） |
| BRADYCARDIA_THRESH | 50.0 | 心动过缓阈值（BPM） |
| TACHYCARDIA_THRESH | 120.0 | 心动过速阈值（BPM） |
| APNEA_SECONDS | 20 | 呼吸暂停判定时间（秒） |
| ALERT_DEBOUNCE | 5 | 告警去抖动次数 |

## 附录：临床参考值

| 指标 | 正常范围 | 本模块阈值 |
|------|----------|-----------|
| 呼吸率（成人） | 12-20 BPM | 12 / 25 |
| 呼吸率（儿童） | 20-30 BPM | 需调整 |
| 心率（成人静息） | 60-100 BPM | 50 / 120 |
| 心率（运动员） | 40-60 BPM | 需调整 |
| 呼吸暂停 | < 10 秒 | 20 秒 |
