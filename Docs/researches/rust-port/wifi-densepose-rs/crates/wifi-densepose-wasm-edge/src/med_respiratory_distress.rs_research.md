# med_respiratory_distress.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
本模块是 **ADR-041 Category 1 Medical** 类别的核心组件，专门用于检测病理性呼吸模式。作为 WiFi-DensePose WASM Edge 子系统的一部分，它通过分析主机 CSI (Channel State Information) 管道提供的呼吸数据，实现呼吸窘迫的早期预警。

### 1.2 应用场景
- **ICU/CCU监护**: 危重患者呼吸模式连续监测
- **睡眠呼吸障碍**: 夜间呼吸异常检测
- **COPD管理**: 慢性阻塞性肺病患者居家监测
- **心衰监测**: 检测 Cheyne-Stokes 呼吸 (心源性呼吸模式)
- **新生儿监护**: 早产儿呼吸暂停和窘迫检测

### 1.3 核心职责
1. 检测呼吸过速 (Tachypnea): 持续呼吸率 > 25 BPM
2. 检测费力呼吸 (Labored breathing): 幅度方差相对于基线显著升高
3. 检测 Cheyne-Stokes 呼吸: 通过自相关检测 30-90 秒周期性
4. 计算综合呼吸窘迫评分 (0-100)

---

## 2. 功能点目的

### 2.1 检测事件类型

| 事件ID | 事件名称 | 触发条件 | 临床意义 |
|--------|----------|----------|----------|
| 120 | TACHYPNEA | 持续呼吸率 > 25 BPM 超过8秒 | 呼吸过速，可能指示缺氧、感染或代谢性酸中毒 |
| 121 | LABORED_BREATHING | 方差比率 > 3倍基线 | 费力呼吸，可能指示气道阻塞或肺顺应性下降 |
| 122 | CHEYNE_STOKES | 检测到 30-90 秒周期性 | Cheyne-Stokes呼吸，常见于严重心衰 |
| 123 | RESP_DISTRESS_LEVEL | 每30秒定期报告 | 综合窘迫评分 0-100 |

### 2.2 设计约束
- **预算**: H (< 10ms) - 每帧处理时间必须小于10毫秒
- **频率**: ~1 Hz - 与主机定时器同步
- **内存**: 使用固定大小的环形缓冲区，无堆分配
- **兼容性**: 支持 `no_std` 环境，可在 WASM 中运行

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct RespiratoryDistressDetector {
    // 环形缓冲区
    bpm_buf: [f32; AC_WINDOW],      // 呼吸BPM历史 (120秒)
    bpm_idx: usize,
    bpm_len: usize,

    var_buf: [f32; VAR_WINDOW],     // 方差历史 (60秒)
    var_idx: usize,
    var_len: usize,

    // 基线统计 (Welford算法)
    var_mean: f32,                  // 方差运行均值
    var_count: u32,                 // 样本计数

    // 防抖/冷却
    tachy_count: u8,                // 呼吸过速持续计数
    cd_tachy: u16,                  // 呼吸过速冷却
    cd_labored: u16,                // 费力呼吸冷却
    cd_cs: u16,                     // Cheyne-Stokes冷却

    // 综合窘迫评分
    last_distress: f32,

    frame_count: u32,
}
```

### 3.2 关键常量定义

```rust
const TACHYPNEA_THRESH: f32 = 25.0;         // 呼吸过速阈值 (BPM)
const SUSTAINED_SECS: u8 = 8;               // 持续检测秒数
const VAR_WINDOW: usize = 60;               // 方差窗口 (秒)
const LABORED_VAR_RATIO: f32 = 3.0;         // 费力呼吸方差比率阈值
const AC_WINDOW: usize = 120;               // 自相关窗口 (秒)
const CS_PEAK_THRESH: f32 = 0.35;           // Cheyne-Stokes峰值阈值
const CS_LAG_MIN: usize = 30;               // Cheyne-Stokes周期下限 (秒)
const CS_LAG_MAX: usize = 90;               // Cheyne-Stokes周期上限 (秒)
const DISTRESS_REPORT_INTERVAL: u32 = 30;   // 窘迫报告间隔 (秒)
const COOLDOWN_SECS: u16 = 20;              // 冷却时间 (秒)
const BASELINE_SECS: u32 = 60;              // 基线学习期 (秒)
```

### 3.3 核心处理流程

#### 3.3.1 主处理函数 `process_frame`

```rust
pub fn process_frame(
    &mut self,
    breathing_bpm: f32,      // 当前呼吸率
    _phase: f32,             // 保留
    variance: f32,           // 幅度方差 (努力程度代理)
) -> &[(i32, f32)]
```

处理流程：
1. **帧计数递增** 和 **冷却递减**
2. **NaN检查** - 使用 `x != x` 技巧检测 NaN
3. **数据入环** - 有效值存入环形缓冲区
4. **基线更新** - 使用 Welford 在线算法更新方差基线
5. **事件检测**:
   - 呼吸过速检测
   - 费力呼吸检测
   - Cheyne-Stokes 检测
6. **定期报告** - 每30秒计算综合窘迫评分

#### 3.3.2 Welford 在线均值算法

```rust
// Update baseline variance mean (Welford online).
if var_valid && self.frame_count <= BASELINE_SECS {
    self.var_count += 1;
    let d = variance - self.var_mean;
    self.var_mean += d / self.var_count as f32;
}
```

**优点**: 数值稳定，单遍计算，适合流式数据。

#### 3.3.3 呼吸过速检测

```rust
if breathing_bpm > TACHYPNEA_THRESH {
    self.tachy_count = self.tachy_count.saturating_add(1);
    if self.tachy_count >= SUSTAINED_SECS && self.cd_tachy == 0 && n < 4 {
        EVENTS[n] = (EVENT_TACHYPNEA, breathing_bpm);
        n += 1;
        self.cd_tachy = COOLDOWN_SECS;
    }
} else {
    self.tachy_count = 0;  // 重置计数器
}
```

#### 3.3.4 费力呼吸检测

```rust
if self.var_count >= BASELINE_SECS && self.var_mean > 0.001 {
    let current_var = self.recent_var_mean();  // 最近方差均值
    let ratio = current_var / self.var_mean;   // 与基线比率
    if ratio > LABORED_VAR_RATIO && self.cd_labored == 0 && n < 4 {
        EVENTS[n] = (EVENT_LABORED_BREATHING, ratio);
        n += 1;
        self.cd_labored = COOLDOWN_SECS;
    }
}
```

**原理**: 费力呼吸时胸部运动幅度增大，导致 CSI 方差增加。

#### 3.3.5 Cheyne-Stokes 检测 (自相关算法)

```rust
fn detect_cheyne_stokes(&self) -> Option<usize> {
    if self.bpm_len < AC_WINDOW { return None; }

    // 1. 计算均值
    let mut sum = 0.0f32;
    for i in 0..self.bpm_len { sum += self.bpm_buf[i]; }
    let mean = sum / self.bpm_len as f32;

    // 2. 计算方差 (用于归一化)
    let mut var_sum = 0.0f32;
    for i in 0..self.bpm_len {
        let d = self.bpm_buf[i] - mean;
        var_sum += d * d;
    }
    let var = var_sum / self.bpm_len as f32;
    if var < 0.01 { return None; }  // 平坦信号，无周期性

    // 3. 在 Cheyne-Stokes 范围内计算自相关
    let start = if self.bpm_len < AC_WINDOW { 0 } else { self.bpm_idx };
    let mut best_peak = 0.0f32;
    let mut best_lag = 0usize;
    let lag_max = CS_LAG_MAX.min(self.bpm_len - 1);

    for lag in CS_LAG_MIN..=lag_max {
        let mut ac = 0.0f32;
        let samples = self.bpm_len - lag;
        for i in 0..samples {
            let a = self.bpm_buf[(start + i) % AC_WINDOW] - mean;
            let b = self.bpm_buf[(start + i + lag) % AC_WINDOW] - mean;
            ac += a * b;
        }
        let norm_ac = ac / (samples as f32 * var);  // 归一化自相关
        if norm_ac > best_peak {
            best_peak = norm_ac;
            best_lag = lag;
        }
    }

    // 4. 检查峰值是否超过阈值
    if best_peak > CS_PEAK_THRESH {
        Some(best_lag)  // 返回周期 (秒)
    } else {
        None
    }
}
```

**Cheyne-Stokes 呼吸特征**:
- 周期性呼吸增强-减弱模式
- 周期通常为 30-90 秒
- 常见于严重心衰患者
- 自相关峰值出现在周期延迟处

#### 3.3.6 综合窘迫评分计算

```rust
fn compute_distress_score(&self, breathing_bpm: f32, variance: f32) -> f32 {
    let mut score = 0.0f32;

    // 1. 呼吸率分量 (权重 40%)
    // 正常范围 12-20 BPM，中心值 16
    let rate_dev = fabsf(breathing_bpm - 16.0);
    score += (rate_dev / 20.0).min(1.0) * 40.0;

    // 2. 方差分量 (权重 30%)
    if self.var_mean > 0.001 {
        let ratio = variance / self.var_mean;
        score += ((ratio - 1.0).max(0.0) / 5.0).min(1.0) * 30.0;
    }

    // 3. 呼吸过速分量 (权重 20%)
    if breathing_bpm > TACHYPNEA_THRESH {
        score += 20.0;
    }

    // 4. Cheyne-Stokes 分量 (权重 10%)
    if self.cd_cs > 0 && self.cd_cs < COOLDOWN_SECS {
        score += 10.0;
    }

    score.min(100.0)
}
```

**评分权重分配**:
- 呼吸率异常: 40%
- 方差异常: 30%
- 呼吸过速: 20%
- Cheyne-Stokes: 10%

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_respiratory_distress.rs
```

### 4.2 模块导出
在 `lib.rs` 中导出：
```rust
// Category 1: Medical & Health (ADR-041, event IDs 100-199)
pub mod med_sleep_apnea;
pub mod med_cardiac_arrhythmia;
pub mod med_respiratory_distress;  // 本模块
pub mod med_gait_analysis;
pub mod med_seizure_detect;
```

### 4.3 关键函数路径

| 函数 | 行号 | 描述 |
|------|------|------|
| `RespiratoryDistressDetector::new` | 103-120 | 构造函数 |
| `process_frame` | 129-210 | 主处理函数 |
| `recent_var_mean` | 213-220 | 最近方差均值 |
| `detect_cheyne_stokes` | 226-274 | Cheyne-Stokes检测 |
| `compute_distress_score` | 277-301 | 窘迫评分计算 |

### 4.4 测试覆盖

测试模块位于文件底部 (行316-438)：
- `test_init` - 初始化测试
- `test_normal_breathing_no_alerts` - 正常呼吸无警报
- `test_tachypnea_detection` - 呼吸过速检测
- `test_labored_breathing_detection` - 费力呼吸检测
- `test_distress_score_emitted` - 窘迫评分输出
- `test_cheyne_stokes_detection` - Cheyne-Stokes检测
- `test_distress_score_range` - 评分范围验证

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```rust
#[cfg(not(feature = "std"))]
use libm::{sqrtf, fabsf};  // no_std 数学函数
```

### 5.2 主机 API 输入

- `breathing_bpm: f32` - 当前呼吸率 (来自主机 CSI 管道)
- `_phase: f32` - 保留用于未来基于相位的分析
- `variance: f32` - 幅度方差 (努力程度代理)

### 5.3 事件输出

返回事件元组数组 `&[(i32, f32)]`：
- `EVENT_TACHYPNEA` (120) - 呼吸过速 BPM
- `EVENT_LABORED_BREATHING` (121) - 方差比率
- `EVENT_CHEYNE_STOKES` (122) - 周期 (秒)
- `EVENT_RESP_DISTRESS_LEVEL` (123) - 窘迫评分 0-100

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 基线学习期限制
**问题**: 前60秒用于学习基线，期间费力呼吸检测不工作。
**影响**: 启动初期可能漏检。
**缓解**: 使用保守的默认基线值。

#### 6.1.2 自相关计算复杂度
**问题**: Cheyne-Stokes 检测涉及 O(n²) 自相关计算。
**影响**: 在 120 秒窗口上计算可能接近预算限制。
**缓解**: 仅在缓冲区满时计算，且使用高效的环形缓冲区访问。

#### 6.1.3 NaN 污染
**问题**: NaN 可能污染环形缓冲区和基线计算。
**缓解**: 使用 `x != x` 技巧检测并跳过 NaN 值。

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| `frame_count <= BASELINE_SECS` | 学习基线，不检测费力呼吸 |
| `bpm_len < AC_WINDOW` | 不检测 Cheyne-Stokes |
| `var < 0.01` | 自相关返回 None (平坦信号) |
| 冷却期间 | 对应事件被抑制 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **自适应基线**: 基线应随时间缓慢更新以适应患者状态变化
2. **多尺度分析**: 使用多个时间窗口检测不同频率的呼吸异常
3. **呼吸模式分类**: 添加更多呼吸模式 (如 Biot 呼吸、Kussmaul 呼吸)

#### 6.3.2 中期改进
1. **频域分析**: 使用 FFT 替代自相关检测周期性
2. **机器学习**: 轻量级分类器识别复杂呼吸模式
3. **多参数融合**: 结合心率变异性提高预测准确性

#### 6.3.3 长期改进
1. **呼吸努力度量化**: 更精确的呼吸功计算
2. **潮气量估计**: 从 CSI 信号估计呼吸深度
3. **疾病特异性模型**: 针对 COPD、心衰等疾病的专用检测算法

### 6.4 临床验证建议

1. **与呼吸带对比**: 使用胸腹呼吸带作为金标准验证
2. **多疾病队列**: 在 COPD、心衰、正常人群中验证
3. **敏感性/特异性**: 针对各检测指标进行临床验证

---

## 7. 相关文档与参考

- ADR-040: WASM Edge 架构决策记录
- ADR-041: 医疗模块分类与事件ID分配
- `lib.rs`: 模块集成和主机 API 定义
- `med_sleep_apnea.rs`: 相关呼吸监测模块
- `med_cardiac_arrhythmia.rs`: 相关医疗模块

### 7.1 医学参考
- Cheyne-Stokes 呼吸: 周期性呼吸模式，常见于严重心衰
- 呼吸过速定义: 成人 > 20 BPM (模块使用 25 BPM 阈值)
- 费力呼吸: 呼吸功增加，常见于气道阻塞
