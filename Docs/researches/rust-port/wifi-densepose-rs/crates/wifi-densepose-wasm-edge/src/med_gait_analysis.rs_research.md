# med_gait_analysis.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
本模块是 **ADR-041 Category 1 Medical** 类别的核心组件，专注于步态分析和跌倒风险评估。作为 WiFi-DensePose WASM Edge 子系统的一部分，它通过分析 CSI (Channel State Information) 相位方差的周期性来提取步态参数，实现无接触式的行动能力评估。

### 1.2 应用场景
- **老年护理**: 监测老年人步态变化，早期发现跌倒风险
- **康复评估**: 跟踪患者术后或中风后的康复进展
- **神经疾病监测**: 帕金森病、多发性硬化等疾病的步态特征跟踪
- **运动分析**: 运动员步态优化和损伤预防

### 1.3 核心职责
1. 从相位方差周期性中提取步频 (cadence)
2. 检测步态不对称性 (asymmetry)
3. 计算步幅变异性 (stride variability)
4. 识别拖步 (shuffling) 模式
5. 检测慌张步态 (festination)
6. 生成综合跌倒风险评分 (0-100)

---

## 2. 功能点目的

### 2.1 检测事件类型

| 事件ID | 事件名称 | 触发条件 | 临床意义 |
|--------|----------|----------|----------|
| 130 | STEP_CADENCE | 检测到步频 | 步态速度指标，正常范围 80-120 步/分钟 |
| 131 | GAIT_ASYMMETRY | 不对称比率偏离 1.0 > 15% | 左右步幅不平衡，可能指示神经或肌肉问题 |
| 132 | FALL_RISK_SCORE | 定期报告 | 综合跌倒风险评分 0-100 |
| 133 | SHUFFLING_DETECTED | 高步频 + 低能量 | 拖步步态，常见于帕金森病 |
| 134 | FESTINATION | 步频加速 > 1.5 步/分钟/秒 | 慌张步态，帕金森病典型症状 |

### 2.2 设计约束
- **预算**: H (< 10ms) - 每帧处理时间必须小于10毫秒
- **频率**: ~1 Hz - 与主机定时器同步
- **内存**: 使用固定大小的环形缓冲区，无堆分配
- **兼容性**: 支持 `no_std` 环境，可在 WASM 中运行

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct GaitAnalyzer {
    // 相位方差环形缓冲区
    var_buf: [f32; GAIT_WINDOW],        // 60秒窗口
    var_idx: usize,
    var_len: usize,

    // 运动能量环形缓冲区
    energy_buf: [f32; GAIT_WINDOW],

    // 检测到的步间隔 (计时器刻度)
    step_intervals: [f32; MAX_STEPS],   // 最多64步
    step_count: usize,

    // 峰值检测状态
    prev_var: f32,
    prev_prev_var: f32,
    ticks_since_step: u32,              // 距离上次步检测的刻度

    // 步频历史 (用于慌张步态检测)
    cadence_history: [f32; 6],
    cadence_idx: usize,
    cadence_len: usize,

    // 冷却计数器
    cd_shuffle: u16,
    cd_festination: u16,

    // 上次计算结果
    last_cadence: f32,
    last_asymmetry: f32,
    last_fall_risk: f32,

    frame_count: u32,
}
```

### 3.2 关键常量定义

```rust
const GAIT_WINDOW: usize = 60;              // 分析窗口 (秒)
const STEP_PEAK_RATIO: f32 = 1.5;           // 步检测峰值比率
const NORMAL_CADENCE_LOW: f32 = 80.0;       // 正常步频下限
const NORMAL_CADENCE_HIGH: f32 = 120.0;     // 正常步频上限
const SHUFFLE_CADENCE_HIGH: f32 = 140.0;    // 拖步检测高步频阈值
const SHUFFLE_ENERGY_LOW: f32 = 0.3;        // 拖步检测低能量阈值
const FESTINATION_ACCEL: f32 = 1.5;         // 慌张步态加速度阈值
const ASYMMETRY_THRESH: f32 = 0.15;         // 不对称检测阈值
const REPORT_INTERVAL: u32 = 10;            // 报告间隔 (秒)
const MIN_MOTION_ENERGY: f32 = 0.1;         // 最小运动能量
const COOLDOWN_SECS: u16 = 15;              // 冷却时间 (秒)
const MAX_STEPS: usize = 64;                // 最大跟踪步数
```

### 3.3 核心处理流程

#### 3.3.1 主处理函数 `process_frame`

```rust
pub fn process_frame(
    &mut self,
    _phase: f32,           // 代表性相位值
    _amplitude: f32,       // 代表性幅度
    variance: f32,         // 相位方差
    motion_energy: f32,    // 主机报告的运动能量
) -> &[(i32, f32)]
```

处理流程：
1. **帧计数递增** 和 **冷却递减**
2. **数据入环** - 将方差和能量存入环形缓冲区
3. **步检测** - 基于方差峰值检测脚步
4. **周期性分析** - 每 `REPORT_INTERVAL` 帧执行一次
   - 计算步频
   - 计算不对称性
   - 计算变异性
   - 检测拖步
   - 检测慌张步态
   - 计算跌倒风险评分
5. **返回事件数组**

#### 3.3.2 步检测算法

```rust
// 局部最大值检测
if self.frame_count >= 3 && motion_energy > MIN_MOTION_ENERGY {
    if self.prev_var > self.prev_prev_var * STEP_PEAK_RATIO
        && self.prev_var > variance * STEP_PEAK_RATIO
        && self.ticks_since_step >= 1
    {
        // 记录步间隔
        if self.step_count < MAX_STEPS {
            self.step_intervals[self.step_count] = self.ticks_since_step as f32;
            self.step_count += 1;
        }
        self.ticks_since_step = 0;
    }
}
```

**原理**: 脚步落地时会引起相位方差的瞬时峰值，通过检测局部最大值识别步态。

#### 3.3.3 步频计算

```rust
fn compute_cadence(&self) -> f32 {
    if self.step_count < 2 { return 0.0; }
    
    let mut sum = 0.0f32;
    for i in 0..self.step_count {
        sum += self.step_intervals[i];
    }
    let avg_interval = sum / self.step_count as f32;
    if avg_interval < 0.01 { return 0.0; }
    
    60.0 / avg_interval  // 转换为步/分钟
}
```

#### 3.3.4 不对称性计算

```rust
fn compute_asymmetry(&self) -> f32 {
    if self.step_count < 4 { return 1.0; }  // 需要至少4步
    
    let mut odd_sum = 0.0f32;   // 奇数步 (左)
    let mut even_sum = 0.0f32;  // 偶数步 (右)
    let mut odd_n = 0u32;
    let mut even_n = 0u32;
    
    for i in 0..self.step_count {
        if i % 2 == 0 {
            even_sum += self.step_intervals[i];
            even_n += 1;
        } else {
            odd_sum += self.step_intervals[i];
            odd_n += 1;
        }
    }
    
    if odd_n == 0 || even_n == 0 { return 1.0; }
    
    let odd_avg = odd_sum / odd_n as f32;
    let even_avg = even_sum / even_n as f32;
    if even_avg < 0.001 { return 1.0; }
    
    odd_avg / even_avg  // 比率 = 1.0 表示对称
}
```

**解释**: 奇偶步分别对应左右脚，比率偏离 1.0 表示不对称。

#### 3.3.5 变异性计算 (变异系数 CV)

```rust
fn compute_variability(&self) -> f32 {
    if self.step_count < 2 { return 0.0; }
    
    // 计算均值
    let mut sum = 0.0f32;
    for i in 0..self.step_count { sum += self.step_intervals[i]; }
    let mean = sum / self.step_count as f32;
    if mean < 0.001 { return 0.0; }
    
    // 计算标准差
    let mut var_sum = 0.0f32;
    for i in 0..self.step_count {
        let d = self.step_intervals[i] - mean;
        var_sum += d * d;
    }
    let std = sqrtf(var_sum / self.step_count as f32);
    
    std / mean  // 变异系数 (CV)
}
```

#### 3.3.6 慌张步态检测

```rust
fn detect_festination(&self) -> bool {
    if self.cadence_len < 3 { return false; }
    
    // 获取最近3个步频值
    let mut vals = [0.0f32; 6];
    for i in 0..self.cadence_len {
        vals[i] = self.cadence_history[(self.cadence_idx + 6 - self.cadence_len + i) % 6];
    }
    
    let last = self.cadence_len;
    if last < 3 { return false; }
    
    // 计算加速度 (步/分钟/秒)
    let rate = (vals[last - 1] - vals[last - 3]) / 2.0;
    rate > FESTINATION_ACCEL
}
```

**原理**: 慌张步态的特征是步频持续加速。

#### 3.3.7 综合跌倒风险评分

```rust
fn compute_fall_risk(&self, cadence: f32, asymmetry: f32, variability: f32, energy: f32) -> f32 {
    let mut score = 0.0f32;

    // 1. 步频异常 (权重 25%)
    if cadence < NORMAL_CADENCE_LOW {
        score += ((NORMAL_CADENCE_LOW - cadence) / NORMAL_CADENCE_LOW).min(1.0) * 25.0;
    } else if cadence > NORMAL_CADENCE_HIGH {
        score += ((cadence - NORMAL_CADENCE_HIGH) / NORMAL_CADENCE_HIGH).min(1.0) * 15.0;
    }

    // 2. 不对称性 (权重 25%)
    let asym_dev = fabsf(asymmetry - 1.0);
    score += (asym_dev / 0.5).min(1.0) * 25.0;

    // 3. 变异性 (权重 25%)
    score += (variability / 0.5).min(1.0) * 25.0;

    // 4. 低能量 (拖步样) (权重 15%)
    if energy < 0.2 {
        score += 15.0;
    }

    // 5. 慌张步态 (权重 10%)
    if self.cd_festination > 0 && self.cd_festination < COOLDOWN_SECS {
        score += 10.0;
    }

    score.min(100.0)  // 上限 100
}
```

**评分权重分配**:
- 步频异常: 25%
- 不对称性: 25%
- 变异性: 25%
- 低能量: 15%
- 慌张步态: 10%

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_gait_analysis.rs
```

### 4.2 模块导出
在 `lib.rs` 中导出：
```rust
// Category 1: Medical & Health (ADR-041, event IDs 100-199)
pub mod med_sleep_apnea;
pub mod med_cardiac_arrhythmia;
pub mod med_respiratory_distress;
pub mod med_gait_analysis;  // 本模块
pub mod med_seizure_detect;
```

### 4.3 关键函数路径

| 函数 | 行号 | 描述 |
|------|------|------|
| `GaitAnalyzer::new` | 114-136 | 构造函数 |
| `process_frame` | 146-245 | 主处理函数 |
| `compute_cadence` | 248-257 | 步频计算 |
| `compute_asymmetry` | 260-280 | 不对称性计算 |
| `compute_variability` | 283-296 | 变异性计算 |
| `mean_energy` | 299-304 | 平均能量计算 |
| `detect_festination` | 307-318 | 慌张步态检测 |
| `compute_fall_risk` | 321-349 | 跌倒风险评分 |

### 4.4 测试覆盖

测试模块位于文件底部 (行366-495)：
- `test_init` - 初始化测试
- `test_no_events_without_steps` - 无步态无事件
- `test_step_cadence_extraction` - 步频提取
- `test_fall_risk_score_range` - 跌倒风险范围
- `test_asymmetry_detection` - 不对称检测
- `test_shuffling_detection` - 拖步检测
- `test_compute_variability_uniform` - 均匀间隔变异性
- `test_compute_variability_varied` - 变化间隔变异性

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```rust
#[cfg(not(feature = "std"))]
use libm::{sqrtf, fabsf};  // no_std 数学函数
```

### 5.2 主机 API 输入

- `_phase: f32` - 代表性相位值 (保留)
- `_amplitude: f32` - 代表性幅度 (保留)
- `variance: f32` - 相位方差 (步态检测主要输入)
- `motion_energy: f32` - 运动能量 (拖步检测和步检测阈值)

### 5.3 事件输出

返回事件元组数组 `&[(i32, f32)]`：
- `EVENT_STEP_CADENCE` (130) - 步频值
- `EVENT_GAIT_ASYMMETRY` (131) - 不对称比率
- `EVENT_FALL_RISK_SCORE` (132) - 风险评分 0-100
- `EVENT_SHUFFLING_DETECTED` (133) - 拖步检测
- `EVENT_FESTINATION` (134) - 慌张步态

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 步检测假阳性
**问题**: 非步态运动 (如挥手、坐下) 可能产生方差峰值。
**缓解**: 使用 `MIN_MOTION_ENERGY` 阈值和运动能量上下文。

#### 6.1.2 左右脚识别误差
**问题**: 奇偶步假设第一脚是右脚，可能不准确。
**影响**: 不对称性计算可能反向，但幅度正确。

#### 6.1.3 静态缓冲区不安全
**问题**: 使用 `static mut EVENTS` 和 `unsafe` 块。

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| `step_count < 4` | 不计算不对称性 |
| `motion_energy < MIN_MOTION_ENERGY` | 跳过步检测 |
| `cadence_len < 3` | 不检测慌张步态 |
| 冷却期间 | 拖步和慌张步态事件被抑制 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **添加步态状态机**: 区分行走、站立、转身等状态
2. **左右脚校准**: 通过初始几步校准左右脚识别
3. **多窗口分析**: 使用不同时间窗口适应不同步速

#### 6.3.2 中期改进
1. **机器学习分类器**: 使用轻量级模型区分真假步态
2. **个体基线学习**: 学习个人正常步态参数
3. **上下文感知**: 结合时间、位置信息提高准确性

#### 6.3.3 长期改进
1. **3D步态分析**: 利用多天线CSI进行空间步态重建
2. **多传感器融合**: 结合IMU数据提高精度
3. **预测性分析**: 预测跌倒风险趋势而非瞬时评分

### 6.4 临床验证建议

1. **与金标准对比**: 与测力台、动作捕捉系统对比验证
2. **多中心研究**: 在不同人群和环境中验证
3. **敏感性/特异性分析**: 针对各检测指标进行ROC分析

---

## 7. 相关文档与参考

- ADR-040: WASM Edge 架构决策记录
- ADR-041: 医疗模块分类与事件ID分配
- `lib.rs`: 模块集成和主机 API 定义
- `med_sleep_apnea.rs`: 相关医疗模块
- `med_cardiac_arrhythmia.rs`: 相关医疗模块
- `med_seizure_detect.rs`: 相关医疗模块
