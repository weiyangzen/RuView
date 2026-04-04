# exo_happiness_score.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_happiness_score.rs`
- **大小**: 28,269 bytes
- **所属模块**: WiFi-DensePose WASM Edge (ADR-041 Exotic/Research Category)
- **事件ID范围**: 690-694

---

## 一、场景与职责

### 1.1 功能定位
`exo_happiness_score.rs` 实现了一个**基于WiFi CSI生理代理的幸福感评分系统**，属于ADR-041架构中的"Exotic/Research"类别。该模块通过分析六种生理和行为指标，计算复合幸福感评分，并输出8维"幸福向量"供Cognitum Seed向量数据库存储和分析。

### 1.2 应用场景
- **工作场所福祉**: 监测办公环境对员工情绪的影响
- **零售体验优化**: 分析顾客在店内的情绪变化
- **智能家居适应**: 根据居住者情绪自动调节环境
- **健康监测**: 长期情绪趋势追踪，早期发现心理健康问题
- **社交空间设计**: 评估公共空间设计对社交互动的影响

### 1.3 核心职责
1. 从CSI信号中提取六维生理/行为代理指标
2. 计算加权复合幸福感评分 [0, 1]
3. 生成8维幸福向量用于向量数据库存储
4. 检测步态能量、情感效价、社交能量和移动方向
5. 支持事件降采样以减少网络带宽

---

## 二、功能点目的

### 2.1 六维生理代理指标

| 指标 | 权重 | 生理/行为基础 | 幸福感关联 |
|------|------|---------------|------------|
| **步态速度** | 0.25 | 相位变化率（多普勒代理） | 快乐的人步行速度快约12% |
| **步幅规律性** | 0.15 | 步间间隔方差 | 规律步幅关联自信和积极情绪 |
| **动作流畅度** | 0.20 | 相位轨迹平滑度（二阶导） | 流畅动作表示放松，急促表示焦虑 |
| **呼吸平静度** | 0.20 | 0.15-0.5Hz相位振荡 | 慢深呼吸关联积极情绪 |
| **姿势评分** | 0.10 | 子载波间幅度分散度 | 直立姿势信号分散更广 |
| **停留因子** | 0.10 | 感应区内存在时间比例 | 社交空间长时间停留关联参与度 |

### 2.2 输出事件定义

```rust
pub const EVENT_HAPPINESS_SCORE: i32 = 690;       // 复合幸福感 [0=悲伤, 0.5=中性, 1=快乐]
pub const EVENT_GAIT_ENERGY: i32 = 691;           // 步态能量 [0, 1]
pub const EVENT_AFFECT_VALENCE: i32 = 692;        // 情感效价 [0, 1]
pub const EVENT_SOCIAL_ENERGY: i32 = 693;         // 社交能量 [0, 1]
pub const EVENT_TRANSIT_DIRECTION: i32 = 694;     // 移动方向 (1.0=进入, 0.0=离开)
```

### 2.3 8维幸福向量布局

```rust
pub const HAPPINESS_VECTOR_DIM: usize = 8;

// 向量布局（用于Cognitum Seed向量数据库）
happiness_vector[0] = happiness_score;      // 复合幸福感
happiness_vector[1] = gait_speed_norm;      // 步态速度
happiness_vector[2] = stride_regularity;    // 步幅规律性
happiness_vector[3] = movement_fluidity;    // 动作流畅度
happiness_vector[4] = breathing_calm;       // 呼吸平静度
happiness_vector[5] = posture_score;        // 姿势评分
happiness_vector[6] = dwell_factor;         // 停留因子
happiness_vector[7] = social_energy;        // 社交能量
```

---

## 三、具体技术实现

### 3.1 关键数据结构

```rust
pub struct HappinessScoreDetector {
    // 滚动历史缓冲区
    phase_roc: CircularBuffer<16>,           // 相位变化率（步态速度代理）
    step_stats: WelfordStats,                // 步幅统计
    fluidity_buf: CircularBuffer<16>,        // 动作流畅度（相位二阶导）
    breath_hist: CircularBuffer<16>,         // 呼吸历史
    amp_spread_hist: CircularBuffer<8>,      // 幅度分散（姿势代理）
    dwell_buf: CircularBuffer<32>,           // 停留记录
    motion_trend: CircularBuffer<16>,        // 运动趋势（移动方向）
    
    // EMA平滑器
    happiness_ema: Ema,      // 幸福感平滑 (α=0.10)
    gait_ema: Ema,           // 步态平滑 (α=0.12)
    fluidity_ema: Ema,       // 流畅度平滑 (α=0.12)
    social_ema: Ema,         // 社交能量平滑 (α=0.10)
    
    // 状态
    prev_mean_phase: f32,    // 上帧平均相位
    prev_phase_roc: f32,     // 上帧相位变化率
    happiness: f32,          // 当前幸福感
    happiness_vector: [f32; 8],  // 8维向量
    frame_count: u32,
}
```

### 3.2 核心常量配置

```rust
// 缓冲区长度（针对ESP32 20Hz优化）
const PHASE_ROC_LEN: usize = 16;        // 0.8秒步态检测窗口
const STEP_INTERVAL_LEN: usize = 16;    // 步间间隔
const FLUIDITY_BUF_LEN: usize = 16;     // 2-3个步态周期
const BREATH_HIST_LEN: usize = 16;      // 16秒呼吸数据@1Hz
const AMP_SPREAD_LEN: usize = 8;        // 姿势平均窗口
const DWELL_BUF_LEN: usize = 32;        // 1.6秒停留窗口
const MOTION_TREND_LEN: usize = 16;     // 移动方向检测

// EMA平滑因子
const HAPPINESS_ALPHA: f32 = 0.10;
const GAIT_ALPHA: f32 = 0.12;
const FLUIDITY_ALPHA: f32 = 0.12;
const SOCIAL_ALPHA: f32 = 0.10;

// 事件降采样
const EVENT_DECIMATION: u32 = 4;        // 20Hz → 5Hz发射

// 生理阈值
const BASELINE_GAIT_SPEED: f32 = 0.5;   // 基线步态速度
const MAX_GAIT_SPEED: f32 = 2.0;        // 最大期望速度
const CALM_BREATH_LOW: f32 = 6.0;       // 平静呼吸下限
const CALM_BREATH_HIGH: f32 = 14.0;     // 平静呼吸上限
const STRESS_BREATH_THRESH: f32 = 22.0; // 压力呼吸阈值

// 权重
const W_GAIT_SPEED: f32 = 0.25;
const W_STRIDE_REG: f32 = 0.15;
const W_FLUIDITY: f32 = 0.20;
const W_BREATH_CALM: f32 = 0.20;
const W_POSTURE: f32 = 0.10;
const W_DWELL: f32 = 0.10;
```

### 3.3 核心算法流程

```
process_frame(phases, amplitudes, variance, presence, motion_energy, breathing_bpm, heart_rate_bpm)
    │
    ├── 1. 状态更新
    │   ├── frame_count += 1
    │   ├── dwell_buf.push(presence > 0 ? 1.0 : 0.0)
    │   └── motion_trend.push(motion_energy)
    │
    ├── 2. 人员存在检查
    │   └── presence == 0 → return []
    │
    ├── 3. 特征提取
    │   ├── mean_phase = mean(phases)
    │   ├── phase_roc = |mean_phase - prev_mean_phase|
    │   ├── phase_roc_buf.push(phase_roc)
    │   ├── step_stats.update(mean(variance))
    │   ├── phase_accel = |phase_roc - prev_phase_roc|
    │   ├── fluidity_buf.push(phase_accel)
    │   ├── breath_hist.push(breathing_bpm)
    │   └── amp_spread_hist.push(compute_amplitude_spread(amplitudes))
    │
    ├── 4. Warmup检查
    │   └── frame_count < 20 → return []
    │
    ├── 5. 六维特征计算
    │   ├── gait_score = EMA(mean(phase_roc) / MAX_GAIT_SPEED)
    │   ├── stride_regularity = 1 - CV(step_stats)
    │   ├── fluidity = EMA(1 - mean(phase_accel))
    │   ├── breath_calm = compute_breath_calm(breathing_bpm)
    │   │   ├── 6-14 BPM → 1.0
    │   │   ├── < 6 BPM → 0.7
    │   │   └── > 14 BPM → 线性递减
    │   ├── posture_score = mean(amp_spread_hist)
    │   └── dwell_factor = mean(dwell_buf)
    │
    ├── 6. 复合幸福感计算
    │   raw_happiness = 0.25*gait + 0.15*stride + 0.20*fluidity
    │                   + 0.20*breath + 0.10*posture + 0.10*dwell
    │   happiness = EMA(raw_happiness)
    │
    ├── 7. 派生指标计算
    │   ├── gait_energy = 0.6*gait + 0.4*stride_regularity
    │   ├── affect_valence = 0.5*breath + 0.3*fluidity + 0.2*posture
    │   ├── hr_factor = (heart_rate - 60) / 60
    │   ├── raw_social = 0.4*motion + 0.3*dwell + 0.3*hr_factor
    │   ├── social_energy = EMA(raw_social)
    │   └── transit = compute_transit_direction()  // 比较前后半窗口
    │
    ├── 8. 更新幸福向量
    │   └── happiness_vector = [happiness, gait, stride, fluidity, 
    │                           breath, posture, dwell, social]
    │
    └── 9. 事件发射（降采样）
        ├── 每帧: (690, happiness)
        └── 每4帧: (691, gait_energy), (692, affect_valence),
                   (693, social_energy), (694, transit)
```

### 3.4 关键算法详解

#### 3.4.1 幅度分散计算（姿势代理）
```rust
#[inline]
fn compute_amplitude_spread(amplitudes: &[f32]) -> f32 {
    let n = amplitudes.len();
    // 单遍计算均值
    let mut sum = 0.0f32;
    for i in 0..n_use {
        sum += amplitudes[i];
    }
    let mean = sum / n_use as f32;
    
    // 计算方差
    let mut var_sum = 0.0f32;
    for i in 0..n_use {
        let d = amplitudes[i] - mean;
        var_sum += d * d;
    }
    
    // CV² = variance / mean²（避免sqrt）
    let cv_sq = var_sum / (n_use as f32 * mean * mean);
    clamp01(cv_sq)  // 归一化到[0,1]
}
```

#### 3.4.2 移动方向检测
```rust
fn compute_transit_direction(&self) -> f32 {
    let n = self.motion_trend.len();
    let half = n / 2;
    
    // 比较前后半窗口的平均运动能量
    let old_avg = mean of motion_trend[0..half];
    let new_avg = mean of motion_trend[half..n];
    
    // 阈值判断
    if new_avg > old_avg + 0.01 { 1.0 }      // 进入（能量增加）
    else if new_avg < old_avg - 0.01 { 0.0 } // 离开（能量减少）
    else { 0.5 }                              // 不确定
}
```

#### 3.4.3 呼吸平静度计算
```rust
fn compute_breath_calm(&self, bpm: f32) -> f32 {
    if bpm >= 6.0 && bpm <= 14.0 {
        1.0  // 最佳平静范围
    } else if bpm < 6.0 {
        0.7  // 过慢但仍算平静
    } else {
        // 线性递减: 14 BPM → 1.0, 22 BPM → 0.0
        let score = 1.0 - (bpm - 14.0) / (22.0 - 14.0);
        clamp01(score)
    }
}
```

### 3.5 步幅规律性计算
```rust
fn compute_stride_regularity(&self) -> f32 {
    if self.step_stats.count() < 4 { return 0.5; }
    
    let mean = self.step_stats.mean();
    if mean < 1e-6 { return 0.5; }
    
    // 变异系数 CV = std_dev / mean
    let cv = self.step_stats.std_dev() / mean;
    
    // CV = 0 → 1.0 (完全规律)
    // CV = 1.0 → 0.0 (极不规律)
    clamp01(1.0 - cv)
}
```

---

## 四、关键代码路径与文件引用

### 4.1 模块依赖图

```
exo_happiness_score.rs
    │
    ├── 依赖: vendor_common.rs
    │   ├── CircularBuffer<N>      // 滚动缓冲区
    │   ├── Ema                    // 指数移动平均
    │   └── WelfordStats           // 在线统计
    │
    ├── 依赖: libm
    │   └── fabsf                  // 绝对值
    │
    └── 被引用: lib.rs
        ├── pub mod exo_happiness_score (第142行)
        └── 事件类型定义 (第386-391行)
            ├── HAPPINESS_SCORE: i32 = 690
            ├── GAIT_ENERGY: i32 = 691
            ├── AFFECT_VALENCE: i32 = 692
            ├── SOCIAL_ENERGY: i32 = 693
            └── TRANSIT_DIRECTION: i32 = 694
```

### 4.2 关键代码位置

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 常量定义 | 49-121 | 缓冲区长度、EMA因子、阈值、权重 |
| 事件ID定义 | 124-128 | 690-694事件常量 |
| HAPPINESS_VECTOR_DIM | 131 | 向量维度=8 |
| 结构体定义 | 139-187 | HappinessScoreDetector |
| new()构造函数 | 190-213 | const fn初始化 |
| process_frame() | 227-372 | 主处理流程 |
| compute_gait_speed() | 375-385 | 步态速度计算 |
| compute_stride_regularity() | 388-400 | 步幅规律性 |
| compute_fluidity() | 403-416 | 动作流畅度 |
| compute_breath_calm() | 419-431 | 呼吸平静度 |
| compute_posture_score() | 434-447 | 姿势评分 |
| compute_dwell_factor() | 450-460 | 停留因子 |
| compute_transit_direction() | 463-489 | 移动方向 |
| mean_slice() | 516-527 | 均值计算（内联优化） |
| compute_amplitude_spread() | 533-560 | 幅度分散（CV²优化） |
| clamp01() | 563-572 | 限幅函数 |
| 单元测试 | 576-812 | 17个测试用例 |

### 4.3 外部API接口

```rust
/// 主处理入口
pub fn process_frame(
    &mut self,
    phases: &[f32],          // 子载波相位数组
    amplitudes: &[f32],      // 子载波幅度数组
    variance: &[f32],        // 子载波方差数组
    presence: i32,           // 人员存在标志
    motion_energy: f32,      // 运动能量
    breathing_bpm: f32,      // 呼吸率
    heart_rate_bpm: f32,     // 心率
) -> &[(i32, f32)]          // 返回事件数组

/// 状态查询方法
pub fn happiness(&self) -> f32
pub fn happiness_vector(&self) -> &[f32; 8]
pub fn frame_count(&self) -> u32
pub fn reset(&mut self)
```

---

## 五、依赖与外部交互

### 5.1 编译时依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `libm` | 0.2 | `no_std`环境下的fabsf |
| `vendor_common` | 本地 | CircularBuffer, Ema, WelfordStats |

### 5.2 运行时数据流

```
┌─────────────────────────────────────────────────────────────────────┐
│                    幸福感检测数据流                                  │
│                                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────────┐  │
│  │   CSI Raw   │───>│  Tier 2 DSP │───>│  breathing_bpm          │  │
│  │   Data      │    │  (C/ESP-IDF)│    │  heart_rate_bpm         │  │
│  └─────────────┘    └─────────────┘    │  motion_energy          │  │
│                                        │  presence               │  │
│                                        └────────┬────────────────┘  │
│                                                 │                   │
│  ┌──────────────────────────────────────────────┘                   │
│  │                                                                   │
│  ▼                                                                   │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  HappinessScoreDetector                                       │   │
│  │  ┌────────────────────────────────────────────────────────┐   │   │
│  │  │ 六维特征提取                                            │   │   │
│  │  │ ├─ 步态速度 (相位变化率)                                │   │   │
│  │  │ ├─ 步幅规律性 (方差CV)                                  │   │   │
│  │  │ ├─ 动作流畅度 (相位二阶导)                              │   │   │
│  │  │ ├─ 呼吸平静度 (BPM范围映射)                             │   │   │
│  │  │ ├─ 姿势评分 (幅度CV²)                                   │   │   │
│  │  │ └─ 停留因子 (存在时间比例)                              │   │   │
│  │  │                                                         │   │   │
│  │  │ 加权融合 → 幸福感评分 [0,1]                             │   │   │
│  │  │                                                         │   │   │
│  │  │ 8维向量 → Cognitum Seed向量数据库                       │   │   │
│  │  └────────────────────────────────────────────────────────┘   │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                           │                                          │
│                           ▼                                          │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  事件输出 (降采样: 690每帧, 691-694每4帧)                     │   │
│  │  • 690: HAPPINESS_SCORE                                     │   │
│  │  • 691: GAIT_ENERGY                                         │   │
│  │  • 692: AFFECT_VALENCE                                      │   │
│  │  • 693: SOCIAL_ENERGY                                       │   │
│  │  • 694: TRANSIT_DIRECTION                                   │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.3 与Cognitum Seed向量数据库的集成

```rust
// 8维幸福向量可直接用于向量相似度搜索
let vector: [f32; 8] = detector.happiness_vector;

// 使用场景:
// 1. 存储: 将向量写入Cognitum Seed
// 2. 查询: "找到与当前状态相似的过去时刻"
// 3. 聚类: 识别常见的情绪模式
// 4. 异常检测: 发现不寻常的情绪状态
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险
| 风险 | 等级 | 描述 |
|------|------|------|
| **静态可变事件数组** | 中 | `static mut EVENTS` 使用unsafe |
| **除零风险** | 低 | compute_amplitude_spread中检查mean < 1e-6 |
| **数值溢出** | 低 | 所有计算使用f32，范围受clamp01限制 |

#### 6.1.2 性能风险
| 风险 | 等级 | 描述 |
|------|------|------|
| **缓冲区遍历** | 低 | 多次遍历CircularBuffer，但长度短（8-32） |
| **事件降采样** | 低 | 已优化为5Hz发射，减少75%网络流量 |
| **Welford统计** | 低 | O(1)更新，无历史遍历需求 |

#### 6.1.3 准确性风险
| 风险 | 等级 | 描述 |
|------|------|------|
| **文化差异** | 高 | 步态-情绪关联可能因文化而异 |
| **个体差异** | 高 | 基线心率60 BPM固定，不适应个体 |
| **环境干扰** | 中 | 多径效应影响CSI质量 |
| **单一维度** | 中 | 仅使用唤醒维度，忽略效价 |
| **静态姿势** | 中 | 久坐/站立时步态特征失效 |

### 6.2 边界条件

```rust
// Warmup边界
frame_count < 20 → 不发射事件

// 人员存在边界
presence == 0 → 仅更新停留缓冲区，不发射事件

// 呼吸平静度边界
bpm ∈ [6, 14]   → 1.0
bpm < 6         → 0.7
bpm > 22        → 0.0

// 步态边界
phase_roc / MAX_GAIT_SPEED → clamp01

// 规律性边界
CV = 0   → 1.0 (完全规律)
CV >= 1  → 0.0 (极不规律)

// 移动方向边界
new_avg > old_avg + 0.01 → 1.0 (进入)
new_avg < old_avg - 0.01 → 0.0 (离开)
else → 0.5 (不确定)

// 事件降采样边界
frame_count % 4 == 0 → 发射全部5个事件
else → 仅发射HAPPINESS_SCORE
```

### 6.3 改进建议

#### 6.3.1 短期改进
1. **个性化基线学习**: 自适应学习个人基线心率和步态
   ```rust
   // 建议添加
   hr_baseline_ema: Ema,
   gait_baseline_ema: Ema,
   ```

2. **效价维度添加**: 区分积极和消极情绪
   ```rust
   // 建议添加事件
   pub const EVENT_VALENCE: i32 = 695;  // [-1, 1]
   ```

3. **活动类型检测**: 区分行走、站立、坐着等不同活动
   ```rust
   // 建议添加
   pub const EVENT_ACTIVITY_TYPE: i32 = 696;  // 0=静止,1=站立,2=行走
   ```

4. **群体幸福感**: 支持多用户场景的平均幸福感
   ```rust
   // 建议修改
   pub happiness_vector: [f32; 8],  // 当前
   pub group_happiness: f32,        // 群体平均
   ```

#### 6.3.2 中长期改进
1. **机器学习模型**: 用轻量级神经网络替代启发式权重
2. **长期趋势分析**: 添加日/周/月级别的情绪趋势统计
3. **环境因素关联**: 结合时间、天气、光照等外部因素
4. **因果推断**: 识别影响情绪的具体环境变化
5. **干预建议**: 基于检测到的情绪状态推荐改善措施

#### 6.3.3 代码质量改进
1. **消除unsafe**: 重新设计事件发射机制
2. **配置化权重**: 将固定权重改为运行时可配置
3. **更详细的文档**: 添加心理学研究参考
4. **单元测试扩展**: 添加边界条件和极端值测试

### 6.4 测试覆盖分析

当前17个测试用例覆盖：
- ✅ 构造函数和初始状态
- ✅ 无人员存在时的行为
- ✅ 快乐步态检测
- ✅ 平静呼吸检测
- ✅ 输出范围边界
- ✅ 幸福向量维度
- ✅ 事件ID正确性（含降采样）
- ✅ 移动方向检测
- ✅ 重置功能
- ✅ 幅度分散计算
- ✅ 工具函数(clamp01)

**缺失测试**:
- ❌ 极端输入值（NaN, Infinity, 极大值）
- ❌ 长时间运行EMA稳定性
- ❌ 多用户场景
- ❌ 所有六维特征的独立验证
- ❌ 与真实CSI数据的集成测试

### 6.5 ESP32特定优化

```rust
// 当前已实现的优化:
// 1. 使用CV²避免sqrtf (compute_amplitude_spread)
// 2. #[inline]标记小函数
// 3. 降采样减少UDP包率
// 4. 固定大小缓冲区避免堆分配

// 建议的额外优化:
// 1. 使用Q16.16定点数替代f32（如精度足够）
// 2. 循环展开（对于已知小长度循环）
// 3. 考虑使用esp32的DSP指令（如可用）
```

---

## 七、相关参考

### 7.1 心理学研究参考
- **步态与情绪**: Montepare et al., 1987 - 识别快乐、悲伤、愤怒步态
- **呼吸与情绪**: Boiten et al., 1994 - 情绪对呼吸模式的影响
- **姿势与情绪**: Riskind & Gotay, 1982 - 姿势对情绪体验的影响

### 7.2 架构文档
- ADR-040: Tier 3 WASM Edge架构
- ADR-041: Vendor-Integrated模块规范

### 7.3 相关文件
- `vendor_common.rs`: 共享数据结构
- `lib.rs`: 模块注册和事件类型定义
- `exo_emotion_detect.rs`: 相关的情绪检测模块

### 7.4 事件类型映射
在`lib.rs`第386-391行：
```rust
pub const HAPPINESS_SCORE: i32 = 690;
pub const GAIT_ENERGY: i32 = 691;
pub const AFFECT_VALENCE: i32 = 692;
pub const SOCIAL_ENERGY: i32 = 693;
pub const TRANSIT_DIRECTION: i32 = 694;
```

### 7.5 有趣的实现细节
- **CV²优化**: 使用变异系数的平方避免平方根计算，ESP32友好
- **相位二阶导**: 用简单差分近似加速度，检测动作"急促"程度
- **停留因子**: 1.6秒窗口平衡响应速度和稳定性
- **降采样策略**: 核心指标每帧发射，次要指标每4帧发射，节省75%带宽
