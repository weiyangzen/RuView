# sec_panic_motion.rs 深度研究文档

## 1. 场景与职责

### 1.1 业务场景
`sec_panic_motion.rs` 实现**恐慌/异常运动检测**模块，属于 ADR-041 Category 2 Security（安全与防护）类别。该模块用于检测以下紧急场景：
- **恐慌逃跑**: 人员突然快速逃离
- **挣扎求救**: 人员被攻击或陷入困境时的剧烈挣扎
- **突发疾病**: 癫痫发作、心脏病突发导致的异常运动
- **群体骚乱**: 公共场所的突发混乱

### 1.2 核心职责
- **恐慌检测**: 识别高加速度和方向混乱的运动模式
- **挣扎检测**: 检测中等能量但高频率方向变化的运动
- **逃跑检测**: 识别持续高能量但方向一致的运动
- **信号分析**: 基于 Jerk（加速度变化率）和 Entropy（方向熵）双信号分析

### 1.3 事件定义（250系列）
| 事件ID | 事件名称 | 说明 | 值含义 |
|--------|----------|------|--------|
| 250 | PANIC_DETECTED | 恐慌检测 | 严重程度（0-10）|
| 251 | STRUGGLE_PATTERN | 挣扎模式 | 平均 Jerk 值 |
| 252 | FLEEING_DETECTED | 逃跑检测 | 平均运动能量 |

### 1.4 性能预算
- **预算类别**: S (<5ms)
- **实际复杂度**: O(WINDOW) = O(100) 每帧，固定缓冲区

---

## 2. 功能点目的

### 2.1 双信号检测原理

模块基于两个核心信号进行行为分类：

#### 2.1.1 Jerk（加加速度）
- **定义**: 运动能量的变化率（d/dt of velocity proxy）
- **计算**: `jerk = |energy[i] - energy[i-1]|`
- **意义**: 高 Jerk 表示突然、剧烈的运动变化

#### 2.1.2 Entropy（方向熵）
- **定义**: 运动方向变化的不可预测性
- **计算**: 窗口内方向反转次数的比例
- **意义**: 
  - 低熵 = 方向一致（如直线奔跑）
  - 高熵 = 方向混乱（如挣扎、恐慌）

### 2.2 行为分类逻辑

| 行为 | Jerk | Entropy | Energy | 说明 |
|------|------|---------|--------|------|
| **恐慌** | 高 (>2.0) | 高 (>0.35) | 高 | 剧烈且混乱的运动 |
| **挣扎** | 中 (>1.5) | 中 (>0.175) | 中 (<5.0) | 受限空间内的对抗 |
| **逃跑** | 低 (>0.05) | 低 (<0.25) | 高 (>5.0) | 有方向的快速移动 |
| **正常** | 低 | 低 | 低 | 日常活动 |

### 2.3 关键阈值参数

| 参数 | 值 | 说明 |
|------|-----|------|
| WINDOW | 100 帧 (5秒@20Hz) | 分析窗口大小 |
| JERK_THRESH | 2.0 | 恐慌 Jerk 阈值 |
| ENTROPY_THRESH | 0.35 | 恐慌熵阈值 |
| TRIGGER_FRAC | 0.3 | 窗口内需超过阈值的帧比例 |
| STRUGGLE_JERK_THRESH | 1.5 | 挣扎 Jerk 阈值 |
| FLEE_ENERGY_THRESH | 5.0 | 逃跑能量阈值 |
| FLEE_JERK_THRESH | 0.05 | 逃跑最小 Jerk |
| FLEE_MAX_ENTROPY | 0.25 | 逃跑最大熵 |
| MIN_MOTION | 1.0 | 最小运动能量（过滤静止）|
| COOLDOWN | 100 帧 (5秒) | 事件冷却期 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// 恐慌运动检测器
pub struct PanicMotionDetector {
    energy_buf: [f32; WINDOW],      // 运动能量环形缓冲区
    variance_buf: [f32; WINDOW],    // 相位方差缓冲区（预留）
    buf_idx: usize,                 // 缓冲区索引
    buf_filled: bool,               // 缓冲区是否填满
    prev_energy: f32,               // 上一帧能量（Jerk计算）
    prev_energy_init: bool,         // 是否已初始化
    cd_panic: u16,                  // 恐慌事件冷却
    cd_struggle: u16,               // 挣扎事件冷却
    cd_fleeing: u16,                // 逃跑事件冷却
    frame_count: u32,               // 总帧计数
    panic_count: u32,               // 恐慌事件总数
}
```

### 3.2 关键流程

#### 3.2.1 主处理流程（process_frame）
```rust
pub fn process_frame(
    &mut self,
    motion_energy: f32,
    variance_mean: f32,
    _phase_mean: f32,  // 预留参数
    presence: i32,
) -> &[(i32, f32)]
```

**处理步骤**：
1. 更新帧计数器和冷却计数器
2. 存储数据到环形缓冲区
3. 等待缓冲区填满（100帧）
4. 检查 presence
5. 计算窗口统计（Jerk、Entropy、Energy）
6. 执行三种检测逻辑
7. 返回事件数组

#### 3.2.2 窗口统计计算（compute_window_stats）

```rust
fn compute_window_stats(&self) -> (f32, f32, f32, f32) {
    // 返回: (mean_jerk, mean_energy, entropy, high_jerk_frac)
    
    for k in 1..WINDOW {
        let e = self.energy_buf[k];
        let j = fabsf(e - prev_e);  // Jerk
        sum_jerk += j;
        sum_energy += e;
        
        // 高 Jerk 计数
        if j > JERK_THRESH { high_jerk_count += 1; }
        
        // 方向变化检测
        let sign = if e > prev_e + 0.1 { 1 }
                  else if e < prev_e - 0.1 { -1 }
                  else { prev_sign };
        
        if prev_sign != 0 && sign != 0 && sign != prev_sign {
            direction_changes += 1;  // 方向反转
        }
        prev_sign = sign;
        prev_e = e;
    }
    
    let entropy = direction_changes as f32 / n;
    let high_jerk_frac = high_jerk_count as f32 / n;
    (mean_jerk, mean_energy, entropy, high_jerk_frac)
}
```

#### 3.2.3 恐慌检测逻辑

```rust
// 恐慌: 高 Jerk + 高 Entropy + 足够比例的高 Jerk 帧
let is_panic = mean_jerk > JERK_THRESH
    && entropy > ENTROPY_THRESH
    && high_jerk_frac > TRIGGER_FRAC;

if is_panic && self.cd_panic == 0 {
    // 严重程度 = (jerk_ratio) * (entropy_ratio)
    let severity = (mean_jerk / JERK_THRESH) * (entropy / ENTROPY_THRESH);
    EVENTS[ne] = (EVENT_PANIC_DETECTED, severity.min(10.0));
    self.cd_panic = COOLDOWN;
}
```

#### 3.2.4 挣扎检测逻辑

```rust
// 挣扎: 中等 Jerk + 中等 Energy + 一定 Entropy
// 注意: 不检查 high_jerk_frac，因为单个 Jerk 可能不高但平均高
let is_struggle = mean_jerk > STRUGGLE_JERK_THRESH
    && mean_energy < FLEE_ENERGY_THRESH
    && mean_energy > MIN_MOTION
    && entropy > ENTROPY_THRESH * 0.5;

if is_struggle && !is_panic && self.cd_struggle == 0 {
    EVENTS[ne] = (EVENT_STRUGGLE_PATTERN, mean_jerk);
    self.cd_struggle = COOLDOWN;
}
```

#### 3.2.5 逃跑检测逻辑

```rust
// 逃跑: 高 Energy + 低 Entropy（方向一致）+ 最小 Jerk
let is_fleeing = mean_energy > FLEE_ENERGY_THRESH
    && mean_jerk > FLEE_JERK_THRESH
    && entropy < FLEE_MAX_ENTROPY;

if is_fleeing && !is_panic && self.cd_fleeing == 0 {
    EVENTS[ne] = (EVENT_FLEEING_DETECTED, mean_energy);
    self.cd_fleeing = COOLDOWN;
}
```

### 3.3 优先级处理

三种检测有明确的优先级：
1. **Panic** 最高优先级
2. **Struggle** 次之（仅在非 Panic 时触发）
3. **Fleeing** 最低（仅在非 Panic 时触发）

这确保最严重的紧急情况优先上报。

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── sec_panic_motion.rs         # 本文件
├── lib.rs                      # 事件类型常量定义
└── vendor_common.rs            # 共享工具
```

### 4.2 关键代码片段

**数学函数导入**（行19-24）：
```rust
#[cfg(not(feature = "std"))]
use libm::{fabsf, sqrtf};
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
#[cfg(feature = "std")]
fn fabsf(x: f32) -> f32 { x.abs() }
```

**事件定义**（行51-53）：
```rust
pub const EVENT_PANIC_DETECTED: i32 = 250;
pub const EVENT_STRUGGLE_PATTERN: i32 = 251;
pub const EVENT_FLEEING_DETECTED: i32 = 252;
```

**窗口统计计算**（行191-233）：
- 线性回归风格的遍历
- 同时计算 Jerk、Energy、Entropy
- 时间复杂度 O(WINDOW)

**方向变化检测**（行209-222）：
```rust
let sign: i8 = if e > prev_e + 0.1 { 1 }
          else if e < prev_e - 0.1 { -1 }
          else { prev_sign };

if prev_sign != 0 && sign != 0 && sign != prev_sign {
    direction_changes += 1;
}
```

### 4.3 测试覆盖
测试模块（行239-366）包含9个测试用例：
- `test_init`: 初始化测试
- `test_no_events_before_window_filled`: 缓冲区未满不触发
- `test_calm_motion_no_panic`: 平静运动不触发
- `test_panic_detection`: 恐慌检测验证
- `test_no_panic_without_presence`: 无人时不触发
- `test_fleeing_detection`: 逃跑检测验证
- `test_struggle_pattern`: 挣扎模式检测
- `test_low_motion_ignored`: 低运动过滤测试

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 条件 |
|------|------|------|
| libm::fabsf | 绝对值计算 | no_std |
| libm::sqrtf | 平方根（预留）| no_std |

### 5.2 外部输入（Host API）
模块期望从 ESP32 主机接收：
- `motion_energy`: 运动能量值
- `variance_mean`: 相位方差均值（预留）
- `phase_mean`: 相位均值（预留，当前未使用）
- `presence`: 人员存在标志

### 5.3 数学基础
- **Jerk**: 运动学中的加加速度，三阶导数
- **Entropy**: 信息论概念，这里简化为方向变化频率
- **阈值设计**: 基于经验值，需要场景调优

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 阈值敏感性
- **风险**: 硬编码阈值可能不适用于所有场景
- **场景**: 儿童玩耍 vs 成人恐慌的运动特征不同
- **影响**: 可能漏检或误检

#### 6.1.2 窗口延迟
- **风险**: 需要 5 秒（100帧）缓冲区填满才能检测
- **影响**: 紧急情况有 5 秒延迟
- **缓解**: 这是设计权衡，确保信号质量

#### 6.1.3 预留参数未使用
```rust
_variance_mean: f32,
_phase_mean: f32,
```
- **风险**: 接口设计预留了未使用的参数
- **影响**: 可能误导调用方

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 缓冲区未满 | 返回空事件数组 |
| presence = 0 | 跳过检测，返回空数组 |
| mean_energy < 1.0 | 跳过检测（过滤静止）|
| 多个事件同时触发 | Panic 优先，其他被抑制 |
| 冷却期内 | 事件被抑制，计数器递减 |

### 6.3 改进建议

#### 6.3.1 自适应阈值
```rust
pub struct PanicDetectorConfig {
    pub jerk_thresh: f32,
    pub entropy_thresh: f32,
    pub trigger_frac: f32,
}

impl PanicMotionDetector {
    pub fn with_config(config: PanicDetectorConfig) -> Self { ... }
}
```

#### 6.3.2 机器学习增强
```rust
// 使用轻量级分类器（如决策树）替代硬编码规则
pub fn process_frame_ml(&mut self, features: &[f32]) -> BehaviorClass { ... }
```

#### 6.3.3 多尺度分析
```rust
// 不同时间尺度的窗口
const WINDOW_SHORT: usize = 30;   // 1.5秒 - 快速反应
const WINDOW_MEDIUM: usize = 100; // 5秒 - 当前
const WINDOW_LONG: usize = 300;   // 15秒 - 趋势分析
```

#### 6.3.4 预留参数利用
```rust
// 利用 variance_mean 进行信号质量评估
let signal_quality = assess_quality(variance_mean);
if signal_quality < QUALITY_THRESH {
    return &[];  // 信号质量差，跳过检测
}
```

#### 6.3.5 上下文感知
```rust
// 基于时间、地点调整阈值
pub fn set_context(&mut self, ctx: &Context) {
    match ctx.location {
        Location::School => { /* 儿童阈值 */ }
        Location::ElderlyCare => { /* 老人阈值 */ }
        _ => { /* 默认阈值 */ }
    }
}
```

### 6.4 性能特征
- **时间复杂度**: O(WINDOW) = O(100) 每帧
- **空间复杂度**: 2 × 100 × 4B = 800B 缓冲区
- **延迟**: 5秒（缓冲区填满前无输出）
- **预算符合性**: S (<5ms)，线性扫描在预算内

---

## 7. 相关文档与参考

- **ADR-041**: Category 2 Security 模块规范
- **lib.rs**: 事件类型常量（PANIC_DETECTED = 250 等）
- **sec_loitering.rs**: 相关安全模块（徘徊检测）
- **sec_perimeter_breach.rs**: 相关安全模块（周界入侵）
- **运动学基础**: Jerk (m/s³) 概念
- **信息论**: Entropy 在信号分析中的应用
