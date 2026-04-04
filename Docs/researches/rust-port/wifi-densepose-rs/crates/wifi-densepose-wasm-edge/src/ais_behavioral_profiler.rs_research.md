# ais_behavioral_profiler.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`ais_behavioral_profiler.rs` 是 ADR-041 AI Security 模块的行为分析组件，实现基于 Mahalanobis 距离启发的异常评分系统。该模块在 ESP32-S3 的 WASM3 解释器上运行，用于建立正常行为基线并检测偏离行为。

### 1.2 核心职责
- **行为基线建立**: 通过在线学习建立 6 维行为特征的正常分布
- **异常行为检测**: 使用统计方法检测偏离正常模式的行为
- **新模式识别**: 识别与已知模式不同的新行为模式
- **成熟度监控**: 跟踪学习进度并报告模型成熟度

### 1.3 应用场景
| 场景 | 检测目标 |
|------|----------|
| 智能家居 | 异常活动模式（如深夜异常移动） |
| 老年人监护 | 日常生活模式偏离 |
| 安防监控 | 入侵者行为与正常居民差异 |
| 健康监测 | 睡眠质量或活动量突变 |

### 1.4 6维行为特征
1. **presence_rate**: 存在检测率
2. **avg_motion**: 平均运动能量
3. **avg_n_persons**: 平均人数
4. **activity_variance**: 活动方差
5. **transition_rate**: 状态转换率
6. **dwell_time**: 停留时间

---

## 2. 功能点目的

### 2.1 四大核心功能

#### 2.1.1 在线学习 (Online Learning)
- **目的**: 使用 Welford 算法实时更新均值和方差
- **优势**: 无需存储历史数据，内存占用恒定
- **学习周期**: 1000 帧（约 50 秒 @ 20Hz）

#### 2.1.2 异常检测 (Anomaly Detection)
- **目的**: 使用组合 Z-score 检测统计异常
- **阈值**: ANOMALY_Z = 3.0（约 99.7% 置信区间）
- **输出**: BEHAVIOR_ANOMALY 和 PROFILE_DEVIATION 事件

#### 2.1.3 新模式识别 (Novel Pattern Detection)
- **目的**: 识别部分维度偏离但非全局异常的新模式
- **阈值**: NOVEL_Z = 2.0，至少 3 个维度偏离
- **输出**: NOVEL_PATTERN 事件

#### 2.1.4 成熟度报告 (Maturity Reporting)
- **目的**: 通知系统学习阶段完成
- **输出**: PROFILE_MATURITY 事件
- **周期**: 每 72000 帧（约 1 小时）报告一次

### 2.2 事件系统
| 事件 ID | 事件名称 | 触发条件 | 值含义 |
|---------|----------|----------|--------|
| 825 | BEHAVIOR_ANOMALY | 组合 Z-score > 3.0 | 异常分数 |
| 826 | PROFILE_DEVIATION | 异常时 | 偏离最大的维度索引 |
| 827 | NOVEL_PATTERN | ≥3 维度 Z-score > 2.0 | 偏离维度数量 |
| 828 | PROFILE_MATURITY | 学习完成或周期性 | 运行天数 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 Welford 统计器
```rust
#[derive(Clone, Copy)]
struct Welford {
    count: u32,      // 样本计数
    mean: f32,       // 运行均值
    m2: f32,         // 二阶矩（用于计算方差）
}

impl Welford {
    fn update(&mut self, x: f32) {
        self.count += 1;
        let d = x - self.mean;
        self.mean += d / (self.count as f32);
        self.m2 += d * (x - self.mean);
    }
    
    fn variance(&self) -> f32 {
        if self.count < 2 { 0.0 } else { self.m2 / (self.count as f32) }
    }
    
    fn z_score(&self, x: f32) -> f32 {
        let v = self.variance();
        if v < VAR_FLOOR { return 0.0; }
        let z = (x - self.mean) / sqrtf(v);
        if z < 0.0 { -z } else { z }  // 绝对值
    }
}
```

#### 3.1.2 观察窗口
```rust
struct ObsWindow {
    pres: [u8; OBS_WIN],      // 存在状态历史
    motion: [f32; OBS_WIN],   // 运动能量历史
    persons: [u8; OBS_WIN],   // 人数历史
    idx: usize,               // 当前索引
    len: usize,               // 当前长度
}
```

#### 3.1.3 行为分析器主结构
```rust
pub struct BehavioralProfiler {
    stats: [Welford; N_DIM],      // 6 维统计器
    obs: ObsWindow,               // 观察窗口
    mature: bool,                 // 成熟度标志
    frame_count: u32,             // 帧计数
    obs_cycles: u32,              // 观察周期数
    cooldown: u16,                // 冷却计数
    anomaly_count: u32,           // 异常计数
}
```

### 3.2 关键流程

#### 3.2.1 特征提取流程
```
process_frame(present, motion, n_persons)
├── 更新观察窗口
│   └── ObsWindow::push(present, motion, n_persons)
├── 每 OBS_WIN (200) 帧计算特征
│   └── ObsWindow::features() → [f32; 6]
│       ├── presence_rate = occupied_frames / total
│       ├── avg_motion = sum(motion) / total
│       ├── avg_n_persons = sum(persons) / total
│       ├── activity_variance = var(motion)
│       ├── transition_rate = state_changes / total
│       └── dwell_time = avg_consecutive_presence
└── 返回事件列表
```

#### 3.2.2 学习阶段流程
```
if !mature:
├── 对每个维度 d:
│   └── stats[d].update(feat[d])
├── obs_cycles += 1
└── if obs_cycles >= LEARNING_FRAMES / OBS_WIN:
    ├── mature = true
    └── 发送 PROFILE_MATURITY 事件
```

#### 3.2.3 检测阶段流程
```
if mature:
├── 计算各维度 Z-score
│   └── z[d] = stats[d].z_score(feat[d])
├── 计算组合 Z-score
│   └── cz = sqrt(sum(z²) / N_DIM)
├── 统计高 Z-score 维度数
│   └── hi_z = count(z > NOVEL_Z)
├── 更新统计器 (学习新模式)
│   └── stats[d].update(feat[d])
└── 如果冷却完成:
    ├── if cz > ANOMALY_Z:
    │   ├── 发送 BEHAVIOR_ANOMALY
    │   └── 发送 PROFILE_DEVIATION (最大偏离维度)
    └── if hi_z >= NOVEL_MIN:
        └── 发送 NOVEL_PATTERN
```

### 3.3 算法细节

#### 3.3.1 Welford 在线算法
Welford 算法是一种数值稳定的在线均值和方差计算方法：

```
初始化: count = 0, mean = 0, M2 = 0

对于每个新值 x:
    count += 1
    delta = x - mean
    mean += delta / count
    delta2 = x - mean
    M2 += delta * delta2

方差 = M2 / count
```

**优势**:
- 单遍计算，无需存储所有数据
- 数值稳定性优于朴素算法
- 适合嵌入式环境的内存限制

#### 3.3.2 组合 Z-score 计算
```rust
let mut zsq = 0.0f32;
for d in 0..N_DIM {
    let z = self.stats[d].z_score(feat[d]);
    zsq += z * z;
}
let cz = sqrtf(zsq / N_DIM as f32);
```

这实际上是 Mahalanobis 距离的简化版本，假设各维度独立且方差相等。

#### 3.3.3 停留时间计算
```rust
let (mut dsum, mut druns, mut rlen) = (0u32, 0u32, 0u32);
for s in 0..self.len {
    if self.pres[(start + s) % OBS_WIN] == 1 { 
        rlen += 1; 
    } else if rlen > 0 { 
        dsum += rlen; 
        druns += 1; 
        rlen = 0; 
    }
}
if rlen > 0 { dsum += rlen; druns += 1; }
let dwell = if druns > 0 { dsum as f32 / druns as f32 } else { 0.0 };
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── src/
│   ├── ais_behavioral_profiler.rs    # 本模块
│   ├── ais_prompt_shield.rs          # 相关 AI 安全模块
│   ├── lib.rs                        # 模块导出
│   └── ...
└── tests/
    └── vendor_modules_test.rs        # 集成测试
```

### 4.2 关键代码路径

#### 4.2.1 初始化路径
```rust
// ais_behavioral_profiler.rs:117-122
pub const fn new() -> Self {
    Self {
        stats: [Welford::new(); N_DIM],
        obs: ObsWindow::new(),
        mature: false,
        frame_count: 0,
        obs_cycles: 0,
        cooldown: 0,
        anomaly_count: 0,
    }
}
```

#### 4.2.2 主处理路径
```rust
// ais_behavioral_profiler.rs:125-180
pub fn process_frame(&mut self, present: bool, motion: f32, n_persons: u8) -> &[(i32, f32)]
```

#### 4.2.3 在 lib.rs 中的事件定义
```rust
// lib.rs:518-522
pub const BEHAVIOR_ANOMALY: i32 = 825;
pub const PROFILE_DEVIATION: i32 = 826;
pub const NOVEL_PATTERN: i32 = 827;
pub const PROFILE_MATURITY: i32 = 828;
```

### 4.3 测试覆盖
```rust
// ais_behavioral_profiler.rs:189-285
#[cfg(test)]
mod tests {
    #[test]
    fn test_init() { ... }
    #[test]
    fn test_welford() { ... }
    #[test]
    fn test_welford_z_far() { ... }
    #[test]
    fn test_learning_phase() { ... }
    #[test]
    fn test_normal_no_anomaly() { ... }
    #[test]
    fn test_anomaly_detection() { ... }
    #[test]
    fn test_obs_features() { ... }
    #[test]
    fn test_maturity_event() { ... }
}
```

### 4.4 集成测试
```rust
// tests/vendor_modules_test.rs:828-870
#[test]
fn ais_behavioral_profiler_init() { ... }

#[test]
fn ais_behavioral_profiler_matures() { ... }

#[test]
fn ais_behavioral_profiler_detects_anomaly() { ... }
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| libm | no_std 环境下 sqrtf | 0.2 |

### 5.2 条件编译
```rust
#[cfg(not(feature = "std"))]
use libm::sqrtf;
#[cfg(feature = "std")]
fn sqrtf(x: f32) -> f32 { x.sqrt() }
```

### 5.3 宿主 API 交互
通过上层模块间接获取输入:
- `csi_get_presence()` → present
- `csi_get_motion_energy()` → motion
- `csi_get_n_persons()` → n_persons

### 5.4 与其他模块关系
```
ais_behavioral_profiler.rs
├── 输入: presence, motion, n_persons
├── 相关: ais_prompt_shield.rs (同属 AI Security)
└── 输出: 825-828 系列事件
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 静态可变事件缓冲区
```rust
static mut EV: [(i32, f32); 4] = [(0, 0.0); 4];
```
- **风险**: 使用 `unsafe` 和 `static mut`
- **缓解**: 在单线程 WASM 环境中相对安全

#### 6.1.2 概念漂移 (Concept Drift)
- **风险**: 环境长期变化可能导致基线过时
- **缓解**: 考虑引入滑动窗口或遗忘因子

#### 6.1.3 维度独立性假设
- **风险**: 假设各维度独立，实际可能存在相关性
- **缓解**: 考虑引入协方差矩阵（内存开销增加）

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| variance < VAR_FLOOR (1e-6) | Z-score 返回 0 |
| obs.len < OBS_WIN | 特征计算使用可用数据 |
| cooldown > 0 | 抑制事件输出 |
| 所有维度 Z-score = 0 | 无异常检测 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **自适应学习率**: 根据环境稳定性调整学习速度
2. **时间衰减**: 引入指数衰减因子处理概念漂移
3. **多时间尺度**: 同时维护短期和长期行为模型

#### 6.3.2 长期改进
1. **协方差矩阵**: 使用完整 Mahalanobis 距离
2. **聚类分析**: 识别多个正常行为模式
3. **异常解释**: 提供异常原因的自然语言描述

#### 6.3.3 代码优化
```rust
// 建议: 使用 const generic 参数化维度
pub struct BehavioralProfiler<const DIM: usize = 6> {
    stats: [Welford; DIM],
    // ...
}

// 建议: 添加配置结构体
pub struct ProfilerConfig {
    learning_frames: u32,
    anomaly_z: f32,
    novel_z: f32,
    obs_window: usize,
}
```

### 6.4 性能特征
- **时间复杂度**: O(OBS_WIN) 每 200 帧 ≈ O(1) 每帧
- **空间复杂度**: O(OBS_WIN + N_DIM) ≈ 424 字节
- **WASM 预算**: < 5ms (S 级预算)
- **学习周期**: 1000 帧 (50 秒 @ 20Hz)

### 6.5 数学验证

#### 6.5.1 Welford 算法正确性
测试用例 `test_welford` 验证:
- 100 个值为 5.0 的样本 → mean ≈ 5.0, variance ≈ 0
- Z-score(5.0) < 0.1, Z-score(200.0) > 3.0

#### 6.5.2 异常检测灵敏度
测试用例 `test_anomaly_detection` 验证:
- 正常行为: 1000 帧学习期，无异常
- 异常注入: motion = 10.0 (正常 0.1-0.3) → 触发 BEHAVIOR_ANOMALY

---

## 7. 参考文档

- [ADR-041] AI Security Module Specification
- Welford, B. P. (1962). "Note on a method for calculating corrected sums of squares and products"
- ESP32-S3 Technical Reference Manual
