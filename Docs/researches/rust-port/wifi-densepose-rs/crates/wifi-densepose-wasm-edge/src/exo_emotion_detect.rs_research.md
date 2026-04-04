# exo_emotion_detect.rs 深度研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_emotion_detect.rs`
- **大小**: 17,659 bytes
- **所属模块**: WiFi-DensePose WASM Edge (ADR-041 Exotic/Research Category)
- **事件ID范围**: 610-613

---

## 一、场景与职责

### 1.1 功能定位
`exo_emotion_detect.rs` 实现了一个**基于WiFi CSI生理信号的情感计算模块**，属于ADR-041架构中的"Exotic/Research"类别。该模块通过分析WiFi信道状态信息(CSI)中的生理特征，无需摄像头或麦克风即可推断用户的情绪状态（唤醒水平、压力、平静、焦虑）。

### 1.2 应用场景
- **隐私敏感环境**: 医院病房、卧室、更衣室等不适合部署摄像头的场所
- **连续情绪监测**: 长期心理健康追踪、压力水平评估
- **智能家居情绪感知**: 根据用户情绪自动调节环境（灯光、音乐、温度）
- **驾驶安全监测**: 检测驾驶员疲劳、焦虑或情绪激动状态

### 1.3 核心职责
1. 从CSI信号中提取四类生理代理指标
2. 计算连续唤醒水平(arousal level) [0, 1]
3. 检测离散情绪状态：平静(calm)、压力(stress)、焦虑/激动(agitation)
4. 输出标准化事件供上层应用消费

---

## 二、功能点目的

### 2.1 生理代理指标

| 指标 | 生理基础 | 情绪关联 |
|------|----------|----------|
| **呼吸模式** | 呼吸频率(BPM)和规律性 | 压力时>20 BPM且浅快；平静时6-10 BPM且深慢 |
| **动作烦躁度** | 高频运动能量 | 焦虑时表现出坐立不安、焦躁动作 |
| **心率代理** | 静息心率升高 | 交感神经激活（压力/焦虑）的指标 |
| **相位方差** | 快速相位波动 | 激烈身体动作的典型特征 |

### 2.2 输出事件定义

```rust
pub const EVENT_AROUSAL_LEVEL: i32 = 610;      // 连续唤醒水平 [0, 1]
pub const EVENT_STRESS_INDEX: i32 = 611;       // 压力指数 [0, 1]
pub const EVENT_CALM_DETECTED: i32 = 612;      // 平静状态检测 (1.0 = 检测到的)
pub const EVENT_AGITATION_DETECTED: i32 = 613; // 焦虑/激动检测 (1.0 = 检测到的)
```

### 2.3 唤醒水平映射
- `0.0` = 深度平静/放松
- `0.5` = 中性基线
- `1.0` = 高唤醒/压力/焦虑

---

## 三、具体技术实现

### 3.1 关键数据结构

```rust
pub struct EmotionDetector {
    // 滚动历史缓冲区
    breath_hist: CircularBuffer<32>,      // 呼吸BPM历史
    hr_hist: CircularBuffer<32>,          // 心率历史
    motion_hist: CircularBuffer<64>,      // 运动能量历史（用于烦躁检测）
    phase_var_hist: CircularBuffer<32>,   // 相位方差历史
    
    // EMA平滑器
    arousal_ema: Ema,      // 唤醒水平平滑 (α=0.12)
    stress_ema: Ema,       // 压力指数平滑 (α=0.10)
    fidget_ema: Ema,       // 烦躁能量平滑 (α=0.15)
    
    // 统计计算
    breath_stats: WelfordStats,  // 呼吸变异性统计
    
    // 状态
    arousal: f32,
    stress_index: f32,
    calm_detected: bool,
    agitation_detected: bool,
    frame_count: u32,
}
```

### 3.2 核心算法流程

```
process_frame(breathing_bpm, heart_rate_bpm, motion_energy, phase, variance)
    │
    ├── 1. 更新滚动缓冲区
    │   ├── breath_hist.push(breathing_bpm)
    │   ├── hr_hist.push(heart_rate_bpm)
    │   ├── motion_hist.push(motion_energy)
    │   └── phase_var_hist.push(variance)
    │
    ├── 2. Warmup检查 (MIN_WARMUP=20帧)
    │   └── 若 frame_count < 20，返回空
    │
    ├── 3. 特征提取
    │   ├── breath_score = compute_breath_score(breathing_bpm)
    │   │   ├── BPM < 6: 异常(0.3)
    │   │   ├── BPM ∈ [6, 10]: 平静(0.0)
    │   │   └── BPM > 10: 线性映射到[0, 1]
    │   ├── hr_score = compute_hr_score(heart_rate_bpm)
    │   │   ├── HR ≤ 70: 0.0
    │   │   └── HR > 70: (HR - 70) * 0.01
    │   ├── fidget_score = EMA(compute_fidget_energy())
    │   │   └── 连续帧间运动能量的均方差
    │   └── phase_var_score = mean(phase_var_hist) / 2.0
    │
    ├── 4. 唤醒水平计算 (加权求和)
    │   raw_arousal = 0.30*breath_score + 0.20*hr_score 
    │                 + 0.30*fidget_score + 0.20*phase_var_score
    │   arousal = EMA(raw_arousal)
    │
    ├── 5. 压力指数计算
    │   raw_stress = 0.4*breath_score + 0.3*hr_score 
    │                + 0.2*fidget_score + 0.1*phase_var_score
    │   stress_index = EMA(raw_stress)
    │
    ├── 6. 离散状态检测
    │   ├── calm_detected = arousal < 0.25 
    │   │   && motion < 0.08 
    │   && breathing ∈ [6, 10] 
    │   && breath_cv < 0.08
    │   └── agitation_detected = arousal > 0.75 
    │       && (motion > 0.6 || fidget > 0.15 || breath_cv > 0.25)
    │
    └── 7. 事件发射
        ├── (610, arousal)
        ├── (611, stress_index)
        ├── (612, 1.0) [if calm_detected]
        └── (613, 1.0) [if agitation_detected]
```

### 3.3 关键算法详解

#### 3.3.1 烦躁能量计算 (Fidget Energy)
```rust
fn compute_fidget_energy(&self) -> f32 {
    let n = self.motion_hist.len();
    let mut energy = 0.0f32;
    for i in 1..n {
        let diff = self.motion_hist.get(i) - self.motion_hist.get(i - 1);
        energy += diff * diff;  // 连续差分的平方和
    }
    energy / (n - 1) as f32     // 均方差作为烦躁度指标
}
```

#### 3.3.2 呼吸变异系数 (CV)
```rust
fn compute_breath_cv(&self) -> f32 {
    // 使用Welford在线算法计算标准差
    let std_dev = sqrtf(variance);
    std_dev / mean  // 变异系数 = 标准差/均值
}
```

### 3.4 权重配置

| 特征 | 唤醒权重 | 压力权重 | 说明 |
|------|----------|----------|------|
| 呼吸评分 | 0.30 | 0.40 | 最重要的情绪指标 |
| 心率评分 | 0.20 | 0.30 | 次要但重要的生理指标 |
| 烦躁能量 | 0.30 | 0.20 | 反映焦虑/不安 |
| 相位方差 | 0.20 | 0.10 | 反映动作激烈程度 |

---

## 四、关键代码路径与文件引用

### 4.1 模块依赖图

```
exo_emotion_detect.rs
    │
    ├── 依赖: vendor_common.rs
    │   ├── CircularBuffer<N>      // 滚动缓冲区
    │   ├── Ema                    // 指数移动平均
    │   └── WelfordStats           // 在线统计
    │
    ├── 依赖: libm
    │   └── sqrtf                  // 平方根计算
    │
    └── 被引用: lib.rs
        └── pub mod exo_emotion_detect (第135行)
```

### 4.2 关键代码位置

| 功能 | 行号范围 | 说明 |
|------|----------|------|
| 常量定义 | 47-115 | 阈值、权重、缓冲区大小 |
| 事件ID定义 | 119-122 | 610-613事件常量 |
| 结构体定义 | 129-156 | EmotionDetector字段 |
| new()构造函数 | 159-175 | const fn初始化 |
| process_frame() | 187-279 | 主处理流程 |
| compute_breath_score() | 283-294 | 呼吸评分算法 |
| compute_hr_score() | 297-303 | 心率评分算法 |
| compute_fidget_energy() | 306-318 | 烦躁能量计算 |
| compute_phase_var_score() | 321-335 | 相位方差评分 |
| compute_breath_cv() | 338-360 | 呼吸变异系数 |
| 单元测试 | 406-533 | 12个测试用例 |

### 4.3 外部API接口

```rust
// 主处理入口
pub fn process_frame(
    &mut self,
    breathing_bpm: f32,      // 来自Tier 2 DSP的呼吸率
    heart_rate_bpm: f32,     // 来自Tier 2 DSP的心率
    motion_energy: f32,      // 来自Tier 2 DSP的运动能量
    _phase: f32,             // 代表性子载波相位值（当前未使用）
    variance: f32,           // 代表性子载波方差
) -> &[(i32, f32)]          // 返回事件数组
```

---

## 五、依赖与外部交互

### 5.1 编译时依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `libm` | 0.2 | `no_std`环境下的数学函数(sqrtf, fabsf) |
| `vendor_common` | 本地 | CircularBuffer, Ema, WelfordStats |

### 5.2 运行时数据流

```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32-S3 Firmware                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │   CSI Raw   │───>│  Tier 2 DSP │───>│  breathing_bpm  │  │
│  │   Data      │    │  (C/ESP-IDF)│    │  heart_rate_bpm │  │
│  └─────────────┘    └─────────────┘    │  motion_energy  │  │
│                                        └────────┬────────┘  │
│                                                 │            │
│  ┌──────────────────────────────────────────────┘            │
│  │                                                           │
│  ▼                                                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  WASM3 Interpreter                                    │   │
│  │  ┌────────────────────────────────────────────────┐  │   │
│  │  │  exo_emotion_detect.rs (WASM模块)              │  │   │
│  │  │  • process_frame()                             │  │   │
│  │  │  • 计算arousal/stress                          │  │   │
│  │  │  • 发射事件610-613                             │  │   │
│  │  └────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  事件总线 (UDP/WebSocket)                             │   │
│  │  → 610: AROUSAL_LEVEL                                 │   │
│  │  → 611: STRESS_INDEX                                  │   │
│  │  → 612: CALM_DETECTED                                 │   │
│  │  → 613: AGITATION_DETECTED                            │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 与Tier 2 DSP的契约

该模块期望从主机固件接收以下预处理信号：
- `breathing_bpm`: 呼吸率估计（典型范围 6-30 BPM）
- `heart_rate_bpm`: 心率估计（典型范围 50-120 BPM）
- `motion_energy`: 聚合运动能量（无单位，典型范围 0-1）
- `variance`: 子载波相位方差

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险
| 风险 | 等级 | 描述 |
|------|------|------|
| **静态可变事件数组** | 中 | `static mut EVENTS` 使用unsafe，存在潜在的并发安全问题 |
| **除零风险** | 低 | `compute_breath_cv()`中已检查mean < 1.0，但边界条件可能遗漏 |

#### 6.1.2 性能风险
| 风险 | 等级 | 描述 |
|------|------|------|
| **堆栈使用** | 低 | 事件数组在栈上分配，但大小固定为4，风险可控 |
| **计算复杂度** | 低 | O(N)复杂度，N为缓冲区长度，符合<10ms预算 |

#### 6.1.3 准确性风险
| 风险 | 等级 | 描述 |
|------|------|------|
| **个体差异** | 高 | 基线心率70 BPM固定，不适应个体生理差异 |
| **环境干扰** | 中 | 多径效应可能影响CSI信号质量 |
| **情绪标签简化** | 中 | 仅使用唤醒维度，忽略效价(valence)维度 |

### 6.2 边界条件

```rust
// Warmup边界
frame_count < 20 → 不发射事件

// 呼吸评分边界
bpm < 6.0        → 0.3 (异常低)
bpm ∈ [6, 10]    → 0.0 (平静范围)
bpm > 20.0       → 1.0 (压力阈值)

// 心率评分边界
hr ≤ 70.0        → 0.0 (基线)
hr > 70.0        → (hr - 70) * 0.01

// 平静检测阈值
arousal < 0.25 && motion < 0.08 && breath_cv < 0.08

// 焦虑检测阈值  
arousal > 0.75 && (motion > 0.6 || fidget > 0.15 || breath_cv > 0.25)
```

### 6.3 改进建议

#### 6.3.1 短期改进
1. **个性化基线**: 添加自适应心率基线学习（使用EMA跟踪个人基线）
   ```rust
   // 建议添加
   hr_baseline_ema: Ema,  // 自适应基线
   ```

2. **效价维度**: 添加情绪效价（正/负情绪）检测
   ```rust
   // 建议添加事件
   pub const EVENT_VALENCE: i32 = 614;  // 效价 [-1, 1]
   ```

3. **置信度输出**: 为检测结果添加置信度分数
   ```rust
   // 建议修改
   EVENT_CALM_DETECTED → (612, confidence)
   ```

#### 6.3.2 中长期改进
1. **多用户支持**: 当前设计假设单用户场景，需要扩展支持多人情绪检测
2. **机器学习模型**: 用轻量级神经网络替代启发式规则（需评估WASM性能）
3. **跨模态融合**: 结合音频（非语音）特征提高准确性
4. **长期趋势分析**: 添加日/周级别的情绪趋势统计

#### 6.3.3 代码质量改进
1. **消除unsafe**: 考虑使用`RefCell`或重新设计API避免`static mut`
2. **阈值配置化**: 将硬编码阈值改为运行时可配置
3. **更详细的文档**: 添加更多算法参考论文链接

### 6.4 测试覆盖分析

当前12个测试用例覆盖：
- ✅ 构造函数和初始状态
- ✅ Warmup行为
- ✅ 平静状态检测
- ✅ 压力状态检测
- ✅ 焦虑状态检测
- ✅ 输出范围边界
- ✅ 事件ID正确性
- ✅ 工具函数(clamp01)
- ✅ 呼吸评分计算
- ✅ 重置功能

**缺失测试**:
- ❌ 极端输入值（NaN, Infinity）
- ❌ 长时间运行稳定性
- ❌ 多线程安全（如适用）
- ❌ 与真实CSI数据的集成测试

---

## 七、相关参考

### 7.1 架构文档
- ADR-040: Tier 3 WASM Edge架构
- ADR-041: Vendor-Integrated模块规范

### 7.2 相关文件
- `vendor_common.rs`: 共享数据结构
- `lib.rs`: 模块注册和事件类型定义
- `Cargo.toml`: 编译配置

### 7.3 事件类型映射
在`lib.rs`第355-359行：
```rust
pub const AROUSAL_LEVEL: i32 = 610;
pub const STRESS_INDEX: i32 = 611;
pub const CALM_DETECTED: i32 = 612;
pub const AGITATION_DETECTED: i32 = 613;
```
