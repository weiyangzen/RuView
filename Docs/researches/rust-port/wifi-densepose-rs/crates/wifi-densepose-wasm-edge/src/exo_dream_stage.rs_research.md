# exo_dream_stage.rs 深度研究文档

## 1. 场景与职责

### 1.1 定位
`exo_dream_stage.rs` 是 ADR-041 Category 6: Exotic / Research（异域/研究）模块，实现非接触式睡眠阶段分类。这是该类别中最复杂的模块之一，使用 WiFi CSI 生理特征进行睡眠监测，无需可穿戴设备或摄像头。

### 1.2 核心职责
- 从 WiFi CSI 信号中提取生理特征
- 分类睡眠阶段：清醒、浅睡（NREM Light）、深睡（NREM Deep）、REM
- 计算睡眠质量指标（效率、REM 比例、深睡比例）
- 跟踪 REM 睡眠周期

### 1.3 科学背景

**睡眠阶段特征**：

| 阶段 | 运动 | 呼吸 | 心率变异 | 微运动 |
|------|------|------|----------|--------|
| 清醒 | 高 | 不规则 | 高 | 有 |
| NREM Light | 低 | 中等规则 | 中等 | 少 |
| NREM Deep | 极低 | 非常规则 | 低 | 极少 |
| REM | 极低 | 不规则 | 高 | 有（肌张力缺失中断）|

**检测挑战**：
- REM 与深睡都有低运动特征
- 需要多特征融合区分
- 非接触信号噪声较大

### 1.4 应用场景
- 家庭睡眠监测（无穿戴）
- 睡眠障碍筛查
- 睡眠质量追踪
- 睡眠研究（非接触替代 PSG）

## 2. 功能点目的

### 2.1 多特征融合

模块使用 4 类特征进行分类：

```rust
// 1. 呼吸规律性 - 呼吸 BPM 的变异系数
const BREATH_CV_VERY_REG: f32 = 0.08;   // 深睡阈值
const BREATH_CV_MOD_REG: f32 = 0.20;    // 中等规则

// 2. 运动能量 - EMA 平滑
const MOTION_LOW_THRESH: f32 = 0.15;    // 低运动阈值
const MOTION_HIGH_THRESH: f32 = 0.5;    // 高运动阈值

// 3. 心率变异性 (HRV)
const HRV_HIGH_THRESH: f32 = 8.0;       // REM 指示
const HRV_LOW_THRESH: f32 = 2.0;        // 深睡指示

// 4. 微运动能量 - 相位高频成分
const MICRO_MOVEMENT_THRESH: f32 = 0.05; // REM 微运动
```

### 2.2 状态机与迟滞

```rust
const STAGE_HYSTERESIS: u32 = 10;  // 0.5秒确认
```

**设计 rationale**：
- 防止睡眠阶段频繁切换
- 模拟睡眠的连续性
- 减少噪声引起的误分类

### 2.3 睡眠质量指标

```rust
// 效率 = 睡眠时间 / 总时间
efficiency = sleep_frames / total_frames * 100%

// 深睡比例 = 深睡时间 / 睡眠时间
deep_ratio = deep_frames / sleep_frames

// REM 比例 = REM 时间 / 睡眠时间
rem_ratio = rem_frames / sleep_frames
```

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct DreamStageDetector {
    // 滚动缓冲区
    breath_hist: CircularBuffer<BREATH_HIST_LEN>,    // 64 样本
    hr_hist: CircularBuffer<HR_HIST_LEN>,            // 64 样本
    phase_buf: CircularBuffer<PHASE_BUF_LEN>,        // 128 样本
    
    // 平滑和统计
    motion_ema: Ema,                  // 运动能量 EMA
    breath_reg_ema: Ema,              // 呼吸规律性 EMA
    breath_stats: WelfordStats,       // 呼吸统计
    hr_stats: WelfordStats,           // 心率统计
    
    // 状态跟踪
    current_stage: SleepStage,        // 当前确认阶段
    candidate_stage: SleepStage,      // 候选阶段
    candidate_count: u32,             // 候选持续帧数
    
    // 计数器
    frame_count: u32,
    sleep_frames: u32,                // 任何睡眠阶段
    rem_frames: u32,
    deep_frames: u32,
    rem_episode_len: u32,             // 当前 REM 周期长度
    last_rem_episode: u32,            // 上一 REM 周期长度
    
    // 特征
    micro_movement: f32,
}
```

### 3.2 睡眠阶段分类器

```rust
fn classify_stage(
    &self,
    motion: f32,
    breath_cv: f32,
    hrv: f32,
    micro_movement: f32,
    presence: i32,
) -> SleepStage {
    // 无人或高运动 -> 清醒
    if presence == 0 || motion > MOTION_HIGH_THRESH {
        return SleepStage::Awake;
    }
    
    // 中等运动 + 不规则呼吸 -> 清醒
    if motion > MOTION_LOW_THRESH && breath_cv > BREATH_CV_MOD_REG {
        return SleepStage::Awake;
    }
    
    // 低运动：区分睡眠阶段
    if motion <= MOTION_LOW_THRESH {
        // 非常规则呼吸 + 低 HRV -> 深睡
        if breath_cv < BREATH_CV_VERY_REG && hrv < HRV_LOW_THRESH {
            return SleepStage::NremDeep;
        }
        
        // 不规则呼吸 + 高 HRV + 微运动 -> REM
        if breath_cv > BREATH_CV_MOD_REG 
            && hrv > HRV_HIGH_THRESH 
            && micro_movement > MICRO_MOVEMENT_THRESH {
            return SleepStage::Rem;
        }
        
        // 高 HRV + 微运动（即使呼吸中等规则）-> REM
        if hrv > HRV_HIGH_THRESH && micro_movement > MICRO_MOVEMENT_THRESH {
            return SleepStage::Rem;
        }
        
        // 默认低运动 -> 浅睡
        return SleepStage::NremLight;
    }
    
    // 中等运动 + 规则呼吸 -> 浅睡
    if breath_cv < BREATH_CV_MOD_REG {
        return SleepStage::NremLight;
    }
    
    SleepStage::Awake
}
```

### 3.3 特征计算

**呼吸变异系数**：
```rust
fn compute_breath_cv(&self) -> f32 {
    let n = self.breath_hist.len();
    if n < 4 {
        return 1.0;  // 数据不足，假设不规则
    }
    
    // 计算均值和方差
    let mut sum = 0.0;
    let mut sum_sq = 0.0;
    for i in 0..n {
        let v = self.breath_hist.get(i);
        sum += v;
        sum_sq += v * v;
    }
    
    let mean = sum / n as f32;
    if mean < 1.0 {
        return 1.0;  // 接近零呼吸率，不规则
    }
    
    let var = sum_sq / n as f32 - mean * mean;
    let std_dev = sqrtf(var.max(0.0));
    std_dev / mean  // 变异系数
}
```

**心率变异性**：
```rust
fn compute_hrv(&self) -> f32 {
    let n = self.hr_hist.len();
    if n < 4 {
        return 0.0;
    }
    
    // 使用 Welford 算法在线计算方差
    self.hr_stats.variance()
}
```

**微运动能量**（相位差分）：
```rust
fn compute_micro_movement(&self) -> f32 {
    let n = self.phase_buf.len();
    if n < 2 {
        return 0.0;
    }
    
    // 使用连续差分作为简单高通滤波器
    let mut energy = 0.0f32;
    for i in 1..n {
        let diff = self.phase_buf.get(i) - self.phase_buf.get(i - 1);
        energy += diff * diff;
    }
    energy / (n - 1) as f32
}
```

### 3.4 迟滞确认

```rust
// 分类候选阶段
let new_stage = self.classify_stage(...);

// 应用迟滞
if new_stage == self.candidate_stage {
    self.candidate_count += 1;
} else {
    self.candidate_stage = new_stage;
    self.candidate_count = 1;
}

// 确认转换
if self.candidate_count >= STAGE_HYSTERESIS 
    && self.candidate_stage != self.current_stage {
    
    // REM 周期边界跟踪
    if self.current_stage == SleepStage::Rem 
        && self.candidate_stage != SleepStage::Rem {
        self.last_rem_episode = self.rem_episode_len;
        self.rem_episode_len = 0;
    }
    
    self.current_stage = self.candidate_stage;
}
```

### 3.5 事件输出

**事件 ID**（600-603 范围）：

| 事件 | ID | 值含义 | 频率 |
|------|-----|--------|------|
| `EVENT_SLEEP_STAGE` | 600 | 0=清醒, 1=浅睡, 2=深睡, 3=REM | 每帧 |
| `EVENT_SLEEP_QUALITY` | 601 | 效率 [0, 100] | 每 20 帧 |
| `EVENT_REM_EPISODE` | 602 | REM 周期长度（帧） | 当 >0 |
| `EVENT_DEEP_SLEEP_RATIO` | 603 | 深睡比例 [0, 1] | 每 20 帧 |

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── exo_dream_stage.rs         # 本文件
├── lib.rs                     # 模块注册 (行134)
└── vendor_common.rs           # CircularBuffer, Ema, WelfordStats
```

### 4.2 关键代码路径

**初始化**：
```
DreamStageDetector::new() -> Self
  ├─ 初始化所有缓冲区
  ├─ 初始化 EMA 和统计器
  └─ 初始状态 Awake
```

**主处理循环**：
```
process_frame(breathing_bpm, heart_rate_bpm, motion_energy, 
              phase, variance, presence) -> &[(i32, f32)]
  ├─ 更新滚动缓冲区
  ├─ 更新 Welford 统计
  ├─ EMA 平滑运动能量
  ├─ 计算呼吸 CV
  ├─ 计算 HRV
  ├─ 计算微运动能量
  ├─ Warmup 检查（40帧）
  ├─ 分类候选阶段
  ├─ 应用迟滞
  ├─ 更新计数器
  ├─ 计算质量指标
  ├─ 构建事件
  └─ 返回事件切片
```

**查询接口**：
```
stage() -> SleepStage
efficiency() -> f32
deep_ratio() -> f32
rem_ratio() -> f32
micro_movement_energy() -> f32
```

### 4.3 依赖关系

```rust
use crate::vendor_common::{CircularBuffer, Ema, WelfordStats};
use libm::sqrtf;
```

**vendor_common.rs 依赖**：
- `CircularBuffer<N>`：存储历史数据
- `Ema`：指数移动平均
- `WelfordStats`：在线均值/方差计算

### 4.4 测试覆盖

| 测试 | 目的 |
|------|------|
| `test_const_new` | 验证初始化 |
| `test_warmup_no_events` | 验证预热期 |
| `test_high_motion_stays_awake` | 验证高运动->清醒 |
| `test_low_motion_regular_breathing_deep_sleep` | 验证深睡检测 |
| `test_no_presence_stays_awake` | 验证无人->清醒 |
| `test_rem_detection_high_hrv_micro_movement` | 验证 REM 检测 |
| `test_sleep_quality_metrics` | 验证质量指标 |
| `test_event_ids_correct` | 验证事件输出 |
| `test_reset` | 验证重置 |
| `test_breath_cv_constant_signal` | 验证 CV 计算 |
| `test_micro_movement_zero_for_constant_phase` | 验证微运动计算 |

## 5. 依赖与外部交互

### 5.1 外部依赖

**vendor_common.rs**：
- `CircularBuffer<const N: usize>`
- `Ema`
- `WelfordStats`

**libm**：
```rust
use libm::sqrtf;
```

**Host API**（预期）：
- `csi_get_bpm_breathing()` - 呼吸频率
- `csi_get_bpm_heartrate()` - 心率
- `csi_get_motion_energy()` - 运动能量
- `csi_get_phase()` - 相位（用于微运动）
- `csi_get_variance()` - 方差
- `csi_get_presence()` - 存在检测

### 5.2 数据流

```
Host Tier 2 DSP
    │
    ├─ breathing_bpm ───┐
    ├─ heart_rate_bpm ──┤
    ├─ motion_energy ───┼──> DreamStageDetector
    ├─ phase ───────────┤         │
    ├─ variance ────────┤         │
    └─ presence ────────┘         │
                                  v
                    事件 (600-603)
                        │
            ┌───────────┼───────────┐
            v           v           v
         睡眠阶段    睡眠质量      REM周期
         实时显示    报告          分析
```

### 5.3 模块关系

```
exo_dream_stage.rs
    │
    ├─ 依赖 vendor_common::{CircularBuffer, Ema, WelfordStats}
    ├─ 与 exo_breathing_sync.rs 平行（同属 Exotic）
    ├─ 与 med_sleep_apnea.rs 相关（医疗级睡眠监测）
    └─ 输入依赖 Host Tier 2 DSP 生理信号提取
```

## 6. 风险、边界与改进建议

### 6.1 潜在风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| R1: 多特征阈值 | 多个硬编码阈值可能不适应所有人 | 考虑个性化校准 |
| R2: REM/深睡混淆 | 两者都有低运动特征，可能误分类 | 微运动特征辅助区分 |
| R3: 信号质量依赖 | 低质量 CSI 导致特征不可靠 | 结合 coherence 模块质量门控 |
| R4: 单人假设 | 假设仅监测单人 | 文档化限制 |

### 6.2 边界条件

```rust
// Warmup 期
if self.frame_count < MIN_WARMUP {  // < 40
    return &[];
}

// 呼吸 CV 计算
if n < 4 {
    return 1.0;  // 数据不足
}
if mean < 1.0 {
    return 1.0;  // 异常低呼吸率
}

// HRV 计算
if n < 4 {
    return 0.0;
}

// 微运动计算
if n < 2 {
    return 0.0;
}

// 除零保护
if self.frame_count == 0 { return 0.0; }
if self.sleep_frames == 0 { return 0.0; }
```

### 6.3 改进建议

**短期**：
1. **个性化阈值**：根据用户历史数据自适应调整
   ```rust
   pub fn calibrate_from_history(&mut self, history: &[SleepSession]) {
       // 学习用户特定的阈值
   }
   ```

2. **信号质量加权**：结合相干性分数加权特征
   ```rust
   let coherence = coherence_monitor.coherence_score();
   let weighted_motion = motion * coherence;
   ```

3. **睡眠 onset 检测**：专门检测入睡时刻
   ```rust
   pub fn detect_sleep_onset(&self) -> Option<u32> {
       // 从清醒到睡眠的转换
   }
   ```

**中期**：
4. **睡眠周期检测**：识别完整的睡眠周期（N1->N2->N3->REM）
5. **觉醒检测**：检测夜间觉醒事件
6. **睡眠呼吸暂停集成**：与 med_sleep_apnea.rs 联动

**长期**：
7. **多模态融合**：结合温度、声音等传感器
8. **睡眠评分算法**：综合多指标生成睡眠评分
9. **睡眠建议生成**：基于模式识别提供改善建议

### 6.4 性能特征

| 指标 | 值 | 备注 |
|------|-----|------|
| 内存占用 | ~3.5 KB | 缓冲区 + 统计器 |
| 每帧计算 | O(buf_len) | 主要在各特征计算 |
| 启动延迟 | 2秒 | 40帧 warmup + 缓冲区填充 |
| 分类延迟 | 0.5秒 | 10帧迟滞 |
| 预算等级 | H (heavy, < 10ms) | 符合要求 |

### 6.5 与医疗级模块对比

| 特性 | exo_dream_stage | med_sleep_apnea |
|------|-----------------|-----------------|
| 定位 | 研究/消费级 | 医疗级 |
| 复杂度 | 高（4特征融合） | 专注（呼吸暂停） |
| 精度 | 中等 | 高 |
| 认证 | 无 | 可能需要 FDA/CE |
| 应用场景 | 健康追踪 | 疾病筛查 |

### 6.6 科学验证建议

为提高该模块的可信度，建议进行：
1. **与 PSG 对比研究**：与多导睡眠图金标准对比
2. **大规模数据集验证**：使用公开睡眠数据集
3. **跨人群测试**：不同年龄、性别、健康状况
4. **长期稳定性测试**：连续多晚监测一致性

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_dream_stage.rs*
