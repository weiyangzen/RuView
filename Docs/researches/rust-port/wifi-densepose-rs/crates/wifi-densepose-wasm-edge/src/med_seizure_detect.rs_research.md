# med_seizure_detect.rs 深度研究文档

## 1. 场景与职责

### 1.2 应用场景
- **癫痫患者居家监护**: 夜间或独处时的发作检测
- **ICU神经监护**: 危重患者非惊厥性癫痫持续状态检测
- **新生儿监护**: 新生儿癫痫发作检测
- **老年护理**: 痴呆患者癫痫发作监测

### 1.3 核心职责
1. 检测强直-阵挛发作 (Tonic-Clonic Seizures)
2. 区分癫痫发作与跌倒 (Falls)
3. 区分癫痫发作与震颤 (Tremor)
4. 识别发作阶段：强直期 → 阵挛期 → 发作后期
5. 提供发作事件计数和状态跟踪

---

## 2. 功能点目的

### 2.1 检测事件类型

| 事件ID | 事件名称 | 触发条件 | 临床意义 |
|--------|----------|----------|----------|
| 140 | SEIZURE_ONSET | 初始发作检测 | 发作开始，需要关注和可能的干预 |
| 141 | SEIZURE_TONIC | 强直期识别 | 肌肉强直阶段，高能量低方差 |
| 142 | SEIZURE_CLONIC | 阵挛期识别 | 节律性抽搐阶段，3-8 Hz 周期性 |
| 143 | POST_ICTAL | 发作后期 | 突然运动停止，患者进入恢复期 |

### 2.2 发作阶段状态机

```
Monitoring → PossibleOnset → Tonic → Clonic → PostIctal → Cooldown → Monitoring
                ↓                              ↓
            (Fall detected)              (Direct to PostIctal)
```

### 2.3 设计约束
- **预算**: S (< 5ms) - 每帧处理时间必须小于5毫秒
- **频率**: ~20 Hz - 与 CSI 帧率同步
- **内存**: 使用固定大小的环形缓冲区，无堆分配
- **兼容性**: 支持 `no_std` 环境，可在 WASM 中运行

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum SeizurePhase {
    Monitoring,      // 正常监测
    PossibleOnset,   // 可能发作 (高能量检测中)
    Tonic,           // 强直期
    Clonic,          // 阵挛期
    PostIctal,       // 发作后期
    Cooldown,        // 发作后冷却
}

pub struct SeizureDetector {
    phase: SeizurePhase,                    // 当前发作阶段

    energy_buf: [f32; ENERGY_WINDOW],       // 运动能量环形缓冲区 (100帧 = 5秒)
    energy_idx: usize,
    energy_len: usize,

    amp_buf: [f32; PHASE_WINDOW],           // 幅度环形缓冲区 (用于节律检测)
    amp_idx: usize,
    amp_len: usize,

    state_frames: u16,                      // 当前子状态连续帧数
    high_energy_frames: u16,                // 高能量连续帧数
    low_energy_frames: u16,                 // 低能量连续帧数 (用于发作后期检测)
    cooldown: u16,                          // 冷却计数器

    seizure_count: u32,                     // 总发作事件计数
    frame_count: u32,                       // 帧计数器
}
```

### 3.2 关键常量定义

```rust
const ENERGY_WINDOW: usize = 100;           // 能量历史窗口 (5秒 @ 20Hz)
const PHASE_WINDOW: usize = 100;            // 相位历史窗口

const HIGH_ENERGY_THRESH: f32 = 2.0;        // 高能量阈值
const TONIC_ENERGY_THRESH: f32 = 1.5;       // 强直期能量阈值
const TONIC_VAR_CEIL: f32 = 0.5;            // 强直期方差上限
const TONIC_MIN_FRAMES: u16 = 20;           // 强直期最小帧数 (1秒)

const CLONIC_PERIOD_MIN: usize = 2;         // 阵挛期最小周期 (帧)
const CLONIC_PERIOD_MAX: usize = 7;         // 阵挛期最大周期 (帧)
const CLONIC_AUTOCORR_THRESH: f32 = 0.30;   // 阵挛期自相关阈值
const CLONIC_MIN_FRAMES: u16 = 30;          // 阵挛期最小帧数 (1.5秒)

const POST_ICTAL_ENERGY_THRESH: f32 = 0.2;  // 发作后期能量阈值
const POST_ICTAL_MIN_FRAMES: u16 = 40;      // 发作后期最小帧数 (2秒)

const FALL_MAX_DURATION: u16 = 10;          // 跌倒最大持续时间 (0.5秒)
const TREMOR_AMPLITUDE_FLOOR: f32 = 0.8;    // 震颤幅度下限
const COOLDOWN_FRAMES: u16 = 200;           // 冷却帧数 (10秒)
const ONSET_MIN_FRAMES: u16 = 10;           // 发作起始最小帧数 (0.5秒)
```

### 3.3 核心处理流程

#### 3.3.1 主处理函数 `process_frame`

```rust
pub fn process_frame(
    &mut self,
    _phase: f32,           // 代表性相位 (保留)
    amplitude: f32,        // 代表性幅度
    motion_energy: f32,    // 主机报告的运动能量
    presence: i32,         // 主机存在标志
) -> &[(i32, f32)]
```

处理流程：
1. **帧计数递增**
2. **数据入环** - 将能量和幅度存入环形缓冲区
3. **存在检查** - 无存在时重置状态机
4. **冷却处理** - 冷却期间跳过检测
5. **状态机处理** - 根据当前阶段执行相应逻辑

#### 3.3.2 状态机实现

**Monitoring 状态**:
```rust
SeizurePhase::Monitoring => {
    if motion_energy > HIGH_ENERGY_THRESH {
        self.high_energy_frames += 1;
        if self.high_energy_frames >= ONSET_MIN_FRAMES {
            // 区分跌倒：跌倒有 <FALL_MAX_DURATION 帧高能量然后下降
            // 已持续 ONSET_MIN_FRAMES，不太可能是跌倒
            self.phase = SeizurePhase::PossibleOnset;
            self.state_frames = self.high_energy_frames;
        }
    } else {
        self.high_energy_frames = 0;
    }
}
```

**PossibleOnset 状态**:
```rust
SeizurePhase::PossibleOnset => {
    self.state_frames += 1;

    // 跌倒判别：短爆发后能量下降
    if motion_energy < HIGH_ENERGY_THRESH * 0.5 {
        if self.state_frames <= FALL_MAX_DURATION {
            // 太短，可能是跌倒或伪影
            self.phase = SeizurePhase::Monitoring;
            self.state_frames = 0;
            self.high_energy_frames = 0;
            return &EVENTS[..n];
        }
    }

    // 检查强直特征：持续高能量 + 低方差
    let energy_var = self.recent_energy_variance();
    if energy_var < TONIC_VAR_CEIL && motion_energy > TONIC_ENERGY_THRESH {
        self.phase = SeizurePhase::Tonic;
        self.state_frames = 0;
        self.seizure_count += 1;
        EVENTS[n] = (EVENT_SEIZURE_ONSET, motion_energy);
        n += 1;
    }

    // 检查阵挛特征 (跳过强直直接进入阵挛)
    if self.phase == SeizurePhase::PossibleOnset
        && self.amp_len >= PHASE_WINDOW && amplitude > TREMOR_AMPLITUDE_FLOOR {
        if let Some(period) = self.detect_rhythm() {
            self.phase = SeizurePhase::Clonic;
            self.state_frames = 0;
            self.seizure_count += 1;
            EVENTS[n] = (EVENT_SEIZURE_ONSET, motion_energy);
            n += 1;
            if n < 4 {
                EVENTS[n] = (EVENT_SEIZURE_CLONIC, period as f32);
                n += 1;
            }
        }
    }

    // 超时处理
    if self.state_frames > 200 {
        self.phase = SeizurePhase::Monitoring;
        self.state_frames = 0;
        self.high_energy_frames = 0;
    }
}
```

**Tonic 状态**:
```rust
SeizurePhase::Tonic => {
    self.state_frames += 1;

    // 检查向阵挛期过渡
    if self.amp_len >= PHASE_WINDOW {
        let energy_var = self.recent_energy_variance();
        if energy_var > TONIC_VAR_CEIL {
            if let Some(period) = self.detect_rhythm() {
                if self.state_frames >= TONIC_MIN_FRAMES && n < 4 {
                    EVENTS[n] = (EVENT_SEIZURE_TONIC, self.state_frames as f32);
                    n += 1;
                }
                self.phase = SeizurePhase::Clonic;
                self.state_frames = 0;
                if n < 4 {
                    EVENTS[n] = (EVENT_SEIZURE_CLONIC, period as f32);
                    n += 1;
                }
            }
        }
    }

    // 检查直接向发作后期过渡
    if motion_energy < POST_ICTAL_ENERGY_THRESH {
        self.low_energy_frames += 1;
        if self.low_energy_frames >= POST_ICTAL_MIN_FRAMES {
            if self.state_frames >= TONIC_MIN_FRAMES && n < 4 {
                EVENTS[n] = (EVENT_SEIZURE_TONIC, self.state_frames as f32);
                n += 1;
            }
            self.phase = SeizurePhase::PostIctal;
            self.state_frames = 0;
        }
    } else {
        self.low_energy_frames = 0;
    }
}
```

**Clonic 状态**:
```rust
SeizurePhase::Clonic => {
    self.state_frames += 1;

    // 检查向发作后期过渡
    if motion_energy < POST_ICTAL_ENERGY_THRESH {
        self.low_energy_frames += 1;
        if self.low_energy_frames >= POST_ICTAL_MIN_FRAMES {
            self.phase = SeizurePhase::PostIctal;
            self.state_frames = 0;
        }
    } else {
        self.low_energy_frames = 0;
    }
}
```

**PostIctal 状态**:
```rust
SeizurePhase::PostIctal => {
    self.state_frames += 1;
    if self.state_frames == 1 && n < 4 {
        EVENTS[n] = (EVENT_POST_ICTAL, 1.0);
        n += 1;
    }

    // 进入冷却期
    if self.state_frames >= POST_ICTAL_MIN_FRAMES {
        self.phase = SeizurePhase::Cooldown;
        self.cooldown = COOLDOWN_FRAMES;
        self.state_frames = 0;
        self.high_energy_frames = 0;
        self.low_energy_frames = 0;
    }
}
```

#### 3.3.3 节律检测 (自相关)

```rust
fn detect_rhythm(&self) -> Option<usize> {
    if self.amp_len < PHASE_WINDOW { return None; }

    let start = self.amp_idx;  // 最旧样本
    let n = self.amp_len;

    // 计算均值
    let mut sum = 0.0f32;
    for i in 0..n { sum += self.amp_buf[i]; }
    let mean = sum / n as f32;

    // 计算方差
    let mut var = 0.0f32;
    for i in 0..n {
        let d = self.amp_buf[i] - mean;
        var += d * d;
    }
    var /= n as f32;
    if var < 0.01 { return None; }

    // 在癫痫频段 (3-8 Hz) 计算自相关
    let mut best_ac = 0.0f32;
    let mut best_lag = 0usize;

    for lag in CLONIC_PERIOD_MIN..=CLONIC_PERIOD_MAX.min(n - 1) {
        let mut ac = 0.0f32;
        let samples = n - lag;
        for i in 0..samples {
            let a = self.amp_buf[(start + i) % PHASE_WINDOW] - mean;
            let b = self.amp_buf[(start + i + lag) % PHASE_WINDOW] - mean;
            ac += a * b;
        }
        let norm = ac / (samples as f32 * var);
        if norm > best_ac {
            best_ac = norm;
            best_lag = lag;
        }
    }

    if best_ac > CLONIC_AUTOCORR_THRESH {
        Some(best_lag)  // 返回周期 (帧)
    } else {
        None
    }
}
```

**频率计算**: 在 20 Hz 采样率下：
- 周期 2 帧 = 10 Hz
- 周期 7 帧 ≈ 2.86 Hz
- 目标频段：3-8 Hz 对应周期 2.5-6.7 帧

#### 3.3.4 能量方差计算

```rust
fn recent_energy_variance(&self) -> f32 {
    if self.energy_len < 4 { return 0.0; }
    
    let n = self.energy_len.min(20);  // 使用最近20帧
    let mut sum = 0.0f32;
    for i in 0..n {
        let idx = (self.energy_idx + ENERGY_WINDOW - n + i) % ENERGY_WINDOW;
        sum += self.energy_buf[idx];
    }
    let mean = sum / n as f32;
    
    let mut var = 0.0f32;
    for i in 0..n {
        let idx = (self.energy_idx + ENERGY_WINDOW - n + i) % ENERGY_WINDOW;
        let d = self.energy_buf[idx] - mean;
        var += d * d;
    }
    var / n as f32
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_seizure_detect.rs
```

### 4.2 模块导出
在 `lib.rs` 中导出：
```rust
// Category 1: Medical & Health (ADR-041, event IDs 100-199)
pub mod med_sleep_apnea;
pub mod med_cardiac_arrhythmia;
pub mod med_respiratory_distress;
pub mod med_gait_analysis;
pub mod med_seizure_detect;  // 本模块
```

### 4.3 关键函数路径

| 函数 | 行号 | 描述 |
|------|------|------|
| `SeizureDetector::new` | 131-147 | 构造函数 |
| `process_frame` | 157-341 | 主处理函数 |
| `recent_energy_variance` | 344-360 | 最近能量方差 |
| `detect_rhythm` | 363-408 | 节律检测 (自相关) |
| `phase` | 411-413 | 当前阶段 getter |
| `seizure_count` | 416-418 | 发作计数 getter |

### 4.4 测试覆盖

测试模块位于文件底部 (行428-557)：
- `test_init` - 初始化测试
- `test_normal_motion_no_seizure` - 正常运动无发作
- `test_fall_discrimination` - 跌倒区分
- `test_seizure_onset_with_sustained_high_energy` - 发作起始检测
- `test_post_ictal_detection` - 发作后期检测
- `test_no_detection_without_presence` - 无存在不检测
- `test_recent_energy_variance` - 方差计算
- `test_cooldown_after_episode` - 发作后冷却

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```rust
#[cfg(not(feature = "std"))]
use libm::{sqrtf, fabsf};  // no_std 数学函数
```

### 5.2 主机 API 输入

- `_phase: f32` - 代表性相位 (保留)
- `amplitude: f32` - 代表性幅度 (节律检测)
- `motion_energy: f32` - 运动能量 (主要输入)
- `presence: i32` - 存在标志 (检测使能)

### 5.3 事件输出

返回事件元组数组 `&[(i32, f32)]`：
- `EVENT_SEIZURE_ONSET` (140) - 发作起始能量
- `EVENT_SEIZURE_TONIC` (141) - 强直期持续帧数
- `EVENT_SEIZURE_CLONIC` (142) - 阵挛期周期 (帧)
- `EVENT_POST_ICTAL` (143) - 发作后期标志

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 假阳性风险
**问题**: 剧烈运动、快速挥手可能被误判为发作。
**缓解**: 
- 跌倒判别逻辑
- 震颤幅度下限
- 持续时间阈值

#### 6.1.2 假阴性风险
**问题**: 非强直-阵挛发作 (如失神发作) 无法检测。
**限制**: 当前仅针对强直-阵挛发作优化。

#### 6.1.3 节律检测窗口限制
**问题**: 需要 100 帧 (5秒) 幅度历史才能检测节律。
**影响**: 发作初期可能无法立即识别阵挛期。

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| `presence < 1` | 重置到 Monitoring 状态 |
| `energy_len < 4` | 方差计算返回 0 |
| `amp_len < PHASE_WINDOW` | 节律检测返回 None |
| 冷却期间 | 所有检测被抑制 |
| `state_frames > 200` | PossibleOnset 超时重置 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **更多伪影抑制**: 添加身体位置变化检测
2. **自适应阈值**: 根据患者基线活动水平调整阈值
3. **发作持续时间记录**: 记录完整发作持续时间

#### 6.3.2 中期改进
1. **多发作类型支持**: 添加肌阵挛、失张力发作检测
2. **发作预测**: 基于发作前活动模式预测发作
3. **视频联动**: 检测到时触发视频记录

#### 6.3.3 长期改进
1. **深度学习分类器**: 使用轻量级神经网络提高准确率
2. **多模态融合**: 结合音频 (发作声音)、视频数据
3. **个性化模型**: 针对个体患者训练的专用模型

### 6.4 临床验证建议

1. **视频脑电图 (VEEG) 对比**: 使用金标准验证检测准确性
2. **多中心研究**: 在不同癫痫类型和年龄组中验证
3. **假阳性分析**: 详细记录和分析所有假阳性事件
4. **响应时间测量**: 测量从发作开始到检测的时间延迟

---

## 7. 相关文档与参考

- ADR-040: WASM Edge 架构决策记录
- ADR-041: 医疗模块分类与事件ID分配
- `lib.rs`: 模块集成和主机 API 定义
- `med_sleep_apnea.rs`: 相关医疗模块
- `med_cardiac_arrhythmia.rs`: 相关医疗模块

### 7.1 医学参考
- 强直-阵挛发作: 癫痫最常见的发作类型
- 发作阶段: 强直期 (肌肉强直) → 阵挛期 (节律性抽搐) → 发作后期 (意识模糊)
- 发作频率: 阵挛期通常为 3-8 Hz
