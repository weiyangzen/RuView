# exo_ghost_hunter.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_ghost_hunter.rs`
- **大小**: 21,440 bytes
- **所属模块**: WiFi-DensePose WASM Edge (ADR-041 Exotic/Research Category)
- **事件ID范围**: 650-653

---

## 一、场景与职责

### 1.1 功能定位
`exo_ghost_hunter.rs` 实现了一个**环境异常检测器**（代号"Ghost Hunter"），属于ADR-041架构中的"Exotic/Research"类别。该模块在房间报告为空（`presence == 0`）时监测CSI信号，检测任何超出噪声底限的扰动，用于发现"无法解释"的环境变化。

### 1.2 应用场景
- **安全监控**: 检测未授权入侵（即使入侵者静止不动）
- **隐藏人员检测**: 发现刻意隐藏的人员（通过呼吸特征）
- **设备故障预警**: 检测HVAC、电器异常运行
- **结构健康监测**: 检测建筑结构异常（裂缝、沉降）
- **环境变化追踪**: 温度、湿度变化导致的信号漂移
- ** paranormal研究**: 检测无法解释的CSI扰动（模块名称来源）

### 1.3 核心职责
1. 建立并维护自适应噪声底限
2. 检测四类异常：脉冲型、周期型、漂移型、随机型
3. 识别隐藏的呼吸特征（隐藏人员检测）
4. 输出异常能量、分类和隐藏存在置信度

---

## 二、功能点目的

### 2.1 异常分类

| 类型 | 代码 | 特征 | 典型来源 |
|------|------|------|----------|
| **脉冲型** | 1 | 短促尖锐瞬态（<5帧） | 物体坠落、结构开裂、门窗撞击 |
| **周期型** | 2 | 可检测的周期性扰动 | HVAC压缩机、洗衣机、害虫活动、隐藏呼吸 |
| **漂移型** | 3 | 缓慢的单调基线偏移 | 温度变化、湿度变化、气体泄漏 |
| **随机型** | 4 | 无明显模式的随机扰动 | EMI干扰、WiFi同频干扰、宇宙射线事件 |

### 2.2 隐藏存在检测
通过检测呼吸特征识别隐藏人员：
- **频率范围**: 0.15-0.5 Hz（9-30 BPM）
- **信号特征**: 低幅度的周期性相位振荡
- **检测方法**: 在特定滞后范围的自相关分析

### 2.3 输出事件定义

```rust
pub const EVENT_ANOMALY_DETECTED: i32 = 650;      // 异常能量 [0, 1]
pub const EVENT_ANOMALY_CLASS: i32 = 651;         // 分类 (1-4)
pub const EVENT_HIDDEN_PRESENCE: i32 = 652;       // 隐藏存在置信度 [0, 1]
pub const EVENT_ENVIRONMENTAL_DRIFT: i32 = 653;   // 漂移幅度
```

---

## 三、具体技术实现

### 3.1 关键数据结构

```rust
pub struct GhostHunterDetector {
    // 噪声底限跟踪（每子载波组）
    noise_floor: [Ema; N_GROUPS],        // 8组，α=0.001（慢适应）
    
    // 异常能量缓冲区
    anomaly_buf: [CircularBuffer<64>; N_GROUPS],  // 每组64点历史
    
    // 周期性检测
    phase_buf: CircularBuffer<64>,       // 相位历史（3.2秒@20Hz）
    autocorr: [f32; MAX_LAG],            // 自相关结果（16滞后）
    
    // 漂移检测
    drift_frames: u32,                   // 同号漂移连续帧数
    drift_sign_positive: bool,           // 漂移方向
    prev_agg_amp: f32,                   // 上帧聚合幅度
    prev_amp_initialized: bool,
    
    // 状态
    active_anomaly_frames: u32,          // 连续异常帧计数
    anomaly_energy_ema: Ema,             // 异常能量平滑
    current_class: AnomalyClass,         // 当前分类
    hidden_presence_score: f32,          // 隐藏存在置信度
    empty_frames: u32,                   // 空房间帧计数
    phase_stats: WelfordStats,           // 相位统计（用于自相关）
    frame_count: u32,
}
```

### 3.2 核心常量配置

```rust
const N_GROUPS: usize = 8;              // 子载波分组数
const MAX_SC: usize = 32;               // 最大子载波数
const ANOMALY_BUF_LEN: usize = 64;      // 异常缓冲区长度
const PHASE_BUF_LEN: usize = 64;        // 相位历史长度
const MAX_LAG: usize = 16;              // 最大自相关滞后
const NOISE_ALPHA: f32 = 0.001;         // 噪声底限适应速率（极慢）
const ANOMALY_SIGMA: f32 = 3.0;         // 异常检测阈值（3σ）
const IMPULSE_MAX_FRAMES: u32 = 5;      // 脉冲型最大持续时间
const PERIOD_THRESHOLD: f32 = 0.4;      // 周期性检测阈值
const DRIFT_MIN_FRAMES: u32 = 30;       // 漂移检测最小帧数
const BREATHING_LAG_MIN: usize = 5;     // 呼吸滞后范围（对应0.4-2.0Hz）
const BREATHING_LAG_MAX: usize = 15;
const HIDDEN_PRESENCE_THRESHOLD: f32 = 0.3;  // 隐藏存在阈值
const MIN_EMPTY_FRAMES: u32 = 40;       // 最小空房间帧数（启动检测）
```

### 3.3 核心算法流程

```
process_frame(phases, amplitudes, variance, presence, motion_energy)
    │
    ├── 1. 人员存在检查
    │   └── presence != 0 → 重置异常状态 → return []
    │
    ├── 2. 数据准备
    │   ├── 限制子载波数 ≤ 32
    │   └── empty_frames += 1
    │
    ├── 3. 子载波分组聚合
    │   ├── 将32个子载波分为8组
    │   └── 每组计算: group_amp, group_var, group_phase
    │
    ├── 4. 噪声底限更新与异常检测
    │   ├── 对每组:
    │   │   ├── noise_floor[g].update(group_var[g])
    │   │   ├── excess = max(0, group_var - floor * 3.0)
    │   │   └── anomaly_buf[g].push(excess)
    │   └── total_anomaly = mean(excess across groups)
    │
    ├── 5. 相位历史更新
    │   ├── agg_phase = mean(group_phase)
    │   ├── phase_buf.push(agg_phase)
    │   └── phase_stats.update(agg_phase)
    │
    ├── 6. Warmup检查
    │   └── empty_frames < 40 → return []
    │
    ├── 7. 异常分类
    │   ├── anomaly_active = total_anomaly > 0.01 || motion > 0.05
    │   ├── 更新 active_anomaly_frames
    │   ├── 漂移检测: 跟踪同号幅度变化
    │   └── 分类决策树:
    │       ├── !anomaly_active → None
    │       ├── active_frames ∈ [1,5] → Impulsive
    │       ├── drift_frames >= 30 → Drift
    │       ├── check_periodicity() == true → Periodic
    │       └── active_frames > 5 → Random
    │
    ├── 8. 隐藏存在检测
    │   └── hidden_presence_score = check_hidden_breathing()
    │       └── 在滞后5-15范围内检查自相关峰值
    │
    └── 9. 事件发射
        ├── (650, anomaly_energy) [if anomaly_active]
        ├── (651, class) [if class != None]
        ├── (652, hidden_score) [if score > 0.3]
        └── (653, drift_mag) [if drift_frames >= 30]
```

### 3.4 关键算法详解

#### 3.4.1 自相关周期性检测
```rust
fn check_periodicity(&mut self) -> bool {
    let fill = self.phase_buf.len();
    if fill < MAX_LAG * 2 { return false; }
    
    let mean = self.phase_stats.mean();
    let var = self.phase_stats.variance();
    if var < 1e-10 { return false; }
    
    // 计算自相关
    for k in 0..MAX_LAG {
        let lag = k + 1;
        let pairs = fill - lag;
        let mut sum = 0.0f32;
        for t in 0..pairs {
            let a = self.phase_buf.get(t) - mean;
            let b = self.phase_buf.get(t + lag) - mean;
            sum += a * b;
        }
        self.autocorr[k] = (sum / pairs as f32) / var;
    }
    
    // 检测峰值: 当前值大于邻域且超过阈值
    for k in 2..MAX_LAG-1 {
        if self.autocorr[k] > self.autocorr[k-1] 
           && self.autocorr[k] > self.autocorr[k+1] 
           && self.autocorr[k] > PERIOD_THRESHOLD {
            return true;
        }
    }
    false
}
```

#### 3.4.2 隐藏呼吸检测
```rust
fn check_hidden_breathing(&self) -> f32 {
    // 与check_periodicity类似，但限定在呼吸频率范围
    let mut max_corr = 0.0f32;
    for lag in BREATHING_LAG_MIN..=BREATHING_LAG_MAX {
        // 计算该滞后的自相关
        let corr = compute_autocorr_at_lag(lag);
        if corr > max_corr { max_corr = corr; }
    }
    clamp01(max_corr)
}
```

#### 3.4.3 漂移检测算法
```rust
// 比较当前与上帧聚合幅度
let amp_delta = agg_amp - self.prev_agg_amp;
let is_positive = amp_delta >= 0.0;

// 检查方向一致性
if is_positive == self.drift_sign_positive {
    self.drift_frames += 1;  // 同方向，继续累积
} else {
    self.drift_frames = 1;   // 方向改变，重置
    self.drift_sign_positive = is_positive;
}

// 漂移事件发射条件
if self.drift_frames >= DRIFT_MIN_FRAMES {
    let drift_mag = fabsf(amp_delta) * self.drift_frames as f32;
    emit(EVENT_ENVIRONMENTAL_DRIFT, drift_mag);
}
```

### 3.5 子载波分组策略

```rust
// 将最多32个子载波分为8组，每组4个
let subs_per = n_sc / N_GROUPS;  // = 4 when n_sc = 32

for g in 0..N_GROUPS {
    let start = g * subs_per;
    let end = if g == N_GROUPS - 1 { n_sc } else { start + subs_per };
    
    // 计算组内均值
    for i in start..end {
        sa += amplitudes[i];
        sv += variance[i];
        sp += phases[i];
    }
    group_amp[g] = sa / count;
    group_var[g] = sv / count;
    group_phase[g] = sp / count;
}
```

---

## 四、关键代码路径与文件引用

### 4.1 模块依赖图

```
exo_ghost_hunter.rs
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
        ├── pub mod exo_ghost_hunter (第139行)
        └── 事件类型定义 (第380-384行)
            ├── EXO_ANOMALY_DETECTED: i32 = 650
            ├── EXO_ANOMALY_CLASS: i32 = 651
            ├── HIDDEN_PRESENCE: i32 = 652
            └── ENVIRONMENTAL_DRIFT: i32 = 653
```

### 4.2 关键代码位置

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 常量定义 | 54-101 | 分组数、缓冲区大小、阈值 |
| 事件ID定义 | 104-107 | 650-653事件常量 |
| AnomalyClass枚举 | 112-120 | 异常类型定义 |
| 结构体定义 | 125-156 | GhostHunterDetector |
| new()构造函数 | 159-187 | const fn初始化 |
| process_frame() | 198-368 | 主处理流程 |
| check_periodicity() | 371-406 | 自相关周期性检测 |
| check_hidden_breathing() | 409-443 | 隐藏呼吸检测 |
| 单元测试 | 478-610 | 12个测试用例 |

### 4.3 外部API接口

```rust
/// 主处理入口
pub fn process_frame(
    &mut self,
    phases: &[f32],          // 子载波相位数组
    amplitudes: &[f32],      // 子载波幅度数组
    variance: &[f32],        // 子载波方差数组
    presence: i32,           // 人员存在标志（必须=0才检测）
    motion_energy: f32,      // 运动能量（辅助检测）
) -> &[(i32, f32)]          // 返回事件数组

/// 状态查询方法
pub fn anomaly_class(&self) -> AnomalyClass
pub fn hidden_presence_confidence(&self) -> f32
pub fn anomaly_energy(&self) -> f32
pub fn empty_frames(&self) -> u32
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
│                    ESP32-S3 空房间场景                               │
│                                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────────┐  │
│  │   CSI Raw   │───>│  Tier 2 DSP │───>│  presence = 0           │  │
│  │   Data      │    │  (C/ESP-IDF)│    │  motion_energy          │  │
│  └─────────────┘    └─────────────┘    └────────┬────────────────┘  │
│                                                  │                   │
│  ┌───────────────────────────────────────────────┘                   │
│  │                                                                   │
│  ▼                                                                   │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  WASM3 Interpreter + GhostHunter                              │   │
│  │  ┌────────────────────────────────────────────────────────┐  │   │
│  │  │  噪声底限适应 (8组，极慢α=0.001)                        │  │   │
│  │  │  ↓                                                       │  │   │
│  │  │  异常检测 (3σ阈值)                                       │  │   │
│  │  │  ↓                                                       │  │   │
│  │  │  分类决策树                                              │  │   │
│  │  │  ├─ 脉冲型 (<5帧)                                        │  │   │
│  │  │  ├─ 漂移型 (30帧同向)                                    │  │   │
│  │  │  ├─ 周期型 (自相关峰值)                                  │  │   │
│  │  │  └─ 随机型 (其他)                                        │  │   │
│  │  │  ↓                                                       │  │   │
│  │  │  隐藏存在检测 (滞后5-15自相关)                           │  │   │
│  │  └────────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                           │                                          │
│                           ▼                                          │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  异常事件输出                                                 │   │
│  │  • 650: ANOMALY_DETECTED (能量)                              │   │
│  │  • 651: ANOMALY_CLASS (1=脉冲,2=周期,3=漂移,4=随机)          │   │
│  │  • 652: HIDDEN_PRESENCE (隐藏人员置信度)                     │   │
│  │  • 653: ENVIRONMENTAL_DRIFT (漂移幅度)                       │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### 5.3 与主检测器的关系

```
┌────────────────────────────────────────┐
│         Tier 2 Presence Detector        │
│  ┌────────────────────────────────┐   │
│  │  主要运动检测                   │   │
│  │  • 大动作 → presence > 0       │   │
│  │  • 静止/微动 → presence = 0    │   │
│  └────────────────────────────────┘   │
└────────────────────────────────────────┘
                   │
       ┌───────────┴───────────┐
       ▼                       ▼
┌─────────────┐        ┌─────────────────┐
│ presence>0  │        │   presence=0    │
│  正常处理    │        │  GhostHunter    │
│  其他模块    │        │  激活检测       │
└─────────────┘        └─────────────────┘
                              │
                              ▼
                       ┌─────────────┐
                       │ 隐藏呼吸检测 │
                       │ 微动检测     │
                       └─────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险
| 风险 | 等级 | 描述 |
|------|------|------|
| **静态可变事件数组** | 中 | `static mut EVENTS` 使用unsafe |
| **除零风险** | 低 | phase_stats.variance()检查已覆盖 |
| **缓冲区溢出** | 低 | 固定大小缓冲区，索引检查完整 |

#### 6.1.2 性能风险
| 风险 | 等级 | 描述 |
|------|------|------|
| **自相关计算** | 中 | O(N*L)复杂度，N=64, L=16，约1k次操作/帧 |
| **内存使用** | 低 | 8个CircularBuffer约2KB，符合预算 |
| **实时性** | 低 | 预算<5ms，当前实现符合要求 |

#### 6.1.3 准确性风险
| 风险 | 等级 | 描述 |
|------|------|------|
| **误报率** | 高 | 环境EMI、邻居WiFi可能导致随机异常 |
| **隐藏检测距离** | 中 | 呼吸检测有效距离有限（<3米） |
| **漂移混淆** | 中 | 温度漂移与某些异常类型难以区分 |
| **多径效应** | 中 | 复杂环境可能产生虚假周期性 |

### 6.2 边界条件

```rust
// 启动边界
presence != 0        → 完全跳过检测
n_sc < N_GROUPS (8)  → 返回空
empty_frames < 40    → 仅更新噪声底限，不发射事件

// 异常检测边界
variance > floor * 3.0 → 标记为异常

// 分类边界
active_frames ∈ [1, 5]  → Impulsive
drift_frames >= 30      → Drift
check_periodicity()     → Periodic
active_frames > 5       → Random

// 隐藏存在边界
hidden_score > 0.3 → 发射HIDDEN_PRESENCE

// 自相关边界
phase_var < 1e-10 → 跳过（信号过于平稳）
```

### 6.3 改进建议

#### 6.3.1 短期改进
1. **自适应阈值**: 根据历史异常率动态调整3σ阈值
   ```rust
   // 建议添加
   anomaly_rate_ema: Ema,  // 跟踪异常发生率
   adaptive_sigma: f32,    // 动态调整
   ```

2. **多频段分析**: 在不同子载波频段分别检测，提高隐藏呼吸检测率
   ```rust
   // 建议修改
   phase_bufs: [CircularBuffer<64>; N_GROUPS],  // 每组独立分析
   ```

3. **时间戳记录**: 添加异常发生时间戳用于事后分析
   ```rust
   // 建议添加
   anomaly_start_time: u32,
   anomaly_duration: u32,
   ```

#### 6.3.2 中长期改进
1. **机器学习分类器**: 用轻量级决策树或SVM替代启发式规则
2. **多传感器融合**: 结合温度、湿度传感器数据提高漂移检测准确性
3. **历史模式学习**: 学习房间正常模式，减少误报
4. **隐藏人员定位**: 利用子载波组差异估计隐藏人员位置
5. **异常溯源**: 通过子载波分析尝试定位异常源方向

#### 6.3.3 代码质量改进
1. **消除unsafe**: 重新设计事件发射机制
2. **配置化阈值**: 所有阈值改为运行时可配置
3. **诊断模式**: 添加详细日志模式用于现场调试
4. **单元测试扩展**: 添加更多边界条件测试

### 6.4 测试覆盖分析

当前12个测试用例覆盖：
- ✅ 构造函数和初始状态
- ✅ 人员存在阻断检测
- ✅ 安静房间无异常
- ✅ 高方差触发异常
- ✅ 异常分类值验证
- ✅ 子载波不足处理
- ✅ 隐藏呼吸检测（模拟）
- ✅ 重置功能

**缺失测试**:
- ❌ 四类异常的具体检测验证
- ❌ 漂移检测的长时间测试
- ❌ 周期性检测的精确频率验证
- ❌ 极端环境条件（极低/极高方差）
- ❌ 多帧连续异常分类转换

### 6.5 性能优化建议

```rust
// 当前自相关计算可优化为FFT-based方法（对于更长序列）
// 但当前64点长度，直接计算更高效

// 可添加早期退出优化
fn check_periodicity_optimized(&mut self) -> bool {
    // 如果相位方差极小，直接返回false
    if self.phase_stats.variance() < 1e-6 {
        return false;
    }
    // ... 原逻辑
}

// 噪声底限更新可跳过极低值（避免异常值污染）
if group_var[g] > self.noise_floor[g].value * 0.1 {
    self.noise_floor[g].update(group_var[g]);
}
```

---

## 七、相关参考

### 7.1 算法参考
- **自相关周期性检测**: 经典信号处理方法
- **3σ异常检测**: 统计过程控制(SPC)标准方法
- **隐藏人员检测**: 基于WiFi CSI的呼吸检测研究

### 7.2 架构文档
- ADR-040: Tier 3 WASM Edge架构
- ADR-041: Vendor-Integrated模块规范

### 7.3 相关文件
- `vendor_common.rs`: 共享数据结构
- `lib.rs`: 模块注册和事件类型定义
- `exo_emotion_detect.rs`: 相关的情绪检测模块（共享生理信号处理逻辑）

### 7.4 事件类型映射
在`lib.rs`第380-384行：
```rust
pub const EXO_ANOMALY_DETECTED: i32 = 650;
pub const EXO_ANOMALY_CLASS: i32 = 651;
pub const HIDDEN_PRESENCE: i32 = 652;
pub const ENVIRONMENTAL_DRIFT: i32 = 653;
```

### 7.5 有趣的实现细节
- **模块名称由来**: "Ghost Hunter"暗示检测"看不见的存在"
- **慢适应噪声底限**: α=0.001意味着约1000帧（50秒）才能完全适应新环境
- **呼吸频率映射**: 滞后5-15@20Hz对应0.4-2.0Hz（24-120 BPM），覆盖成人呼吸和心动过速
