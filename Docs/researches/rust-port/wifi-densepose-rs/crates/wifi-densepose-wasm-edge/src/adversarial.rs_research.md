# adversarial.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`adversarial.rs` 是 WiFi-DensePose WASM Edge 模块的核心安全组件，负责 CSI (Channel State Information) 信号的异常检测与对抗性攻击识别。该模块在 ESP32-S3 的 WASM3 解释器上运行，属于 ADR-040 Tier 3 架构的安全层。

### 1.2 核心职责
- **环境干扰检测**: 识别电器噪声、RF 干扰等环境因素导致的信号异常
- **传感器故障检测**: 检测天线断开、固件缺陷等硬件问题
- **对抗性攻击检测**: 识别重放攻击、信号注入等恶意操作
- **信号一致性保障**: 确保相位和幅度数据在物理可行范围内

### 1.3 应用场景
| 场景 | 检测目标 |
|------|----------|
| 智能家居安全 | 检测信号注入攻击 |
| 工业监控 | 识别传感器故障 |
| 医疗设备 | 确保信号完整性 |
| 安防系统 | 检测干扰和欺骗 |

---

## 2. 功能点目的

### 2.1 四大检测启发式

#### 2.1.1 相位跳变检测 (Phase Jump Detection)
- **目的**: 检测所有子载波上同时出现的大幅度相位不连续
- **物理意义**: 人类运动不可能导致所有子载波同时出现超过阈值的相位变化
- **攻击类型**: 信号注入、快速重放攻击

#### 2.1.2 幅度平坦检测 (Amplitude Flatline Detection)
- **目的**: 检测所有子载波报告相同幅度的异常情况
- **物理意义**: 正常环境下各子载波应有不同的幅度响应
- **故障类型**: 传感器卡住、ADC 故障、固件 bug

#### 2.1.3 能量尖峰检测 (Energy Spike Detection)
- **目的**: 检测总信号能量超过物理边界的情况
- **物理意义**: 信号能量应在合理范围内波动
- **攻击类型**: 大功率干扰、信号放大攻击

#### 2.1.4 一致性检查 (Consistency Check)
- **目的**: 验证相位和幅度数据的相关性
- **物理意义**: 相位和幅度变化应在合理范围内相互关联

### 2.2 关键常量定义
```rust
const MAX_SC: usize = 32;                    // 最大跟踪子载波数
const PHASE_JUMP_THRESHOLD: f32 = 2.5;       // 相位跳变阈值 (弧度)
const MIN_AMPLITUDE_VARIANCE: f32 = 0.001;   // 最小幅度方差
const MAX_ENERGY_RATIO: f32 = 50.0;          // 最大能量比率
const BASELINE_FRAMES: u32 = 100;            // 基线估计帧数
const ANOMALY_COOLDOWN: u16 = 20;            // 异常冷却帧数
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct AnomalyDetector {
    prev_phases: [f32; MAX_SC],          // 上一帧各子载波相位
    baseline_amp: [f32; MAX_SC],         // 基线平均幅度
    baseline_energy: f32,                // 基线总能量
    baseline_count: u32,                 // 基线累积计数
    baseline_sum: [f32; MAX_SC],         // 基线幅度累加和
    baseline_energy_sum: f32,            // 基线能量累加和
    calibrated: bool,                    // 校准完成标志
    phase_initialized: bool,             // 相位初始化标志
    cooldown: u16,                       // 冷却计数器
    anomaly_count: u32,                  // 异常检测总数
}
```

### 3.2 关键流程

#### 3.2.1 校准阶段流程
```
process_frame() 调用
├── 检查冷却状态
├── 基线累积阶段 (calibrated = false)
│   ├── 累加各子载波幅度到 baseline_sum
│   ├── 累加能量到 baseline_energy_sum
│   ├── 初始化 prev_phases
│   └── 达到 BASELINE_FRAMES 后计算基线
│       ├── baseline_amp = baseline_sum / n
│       └── baseline_energy = baseline_energy_sum / n
└── 校准完成后进入检测阶段
```

#### 3.2.2 异常检测流程
```
检测阶段 (calibrated = true)
├── 检查1: 相位跳变
│   ├── 计算每个子载波的相位变化 delta
│   ├── 统计超过 PHASE_JUMP_THRESHOLD 的数量
│   └── 如果 >50% 子载波跳变 → anomaly = true
├── 检查2: 幅度平坦
│   ├── 计算幅度均值和方差
│   └── 方差 < MIN_AMPLITUDE_VARIANCE → anomaly = true
├── 检查3: 能量尖峰
│   ├── 计算当前帧总能量
│   └── 能量比率 > MAX_ENERGY_RATIO → anomaly = true
├── 更新 prev_phases
└── 应用冷却逻辑
    ├── 如果 anomaly && cooldown == 0
    │   ├── anomaly_count += 1
    │   ├── cooldown = ANOMALY_COOLDOWN
    │   └── 返回 true (检测到异常)
    └── 否则返回 false
```

### 3.3 算法细节

#### 3.3.1 相位跳变算法
```rust
let mut jump_count = 0u32;
for i in 0..n_sc {
    let delta = fabsf(phases[i] - self.prev_phases[i]);
    if delta > PHASE_JUMP_THRESHOLD {
        jump_count += 1;
    }
}
// 多数子载波跳变才认为是异常
if n_sc > 0 && jump_count > (n_sc as u32) / 2 {
    anomaly = true;
}
```

#### 3.3.2 幅度方差计算
```rust
// 计算均值
let mut amp_mean = 0.0f32;
for i in 0..n_sc { amp_mean += amplitudes[i]; }
amp_mean /= n_sc as f32;

// 计算方差
let mut amp_var = 0.0f32;
for i in 0..n_sc {
    let d = amplitudes[i] - amp_mean;
    amp_var += d * d;
}
amp_var /= n_sc as f32;

// 方差过低且均值不为零 → 平坦检测
if amp_var < MIN_AMPLITUDE_VARIANCE && amp_mean > 0.01 {
    anomaly = true;
}
```

#### 3.3.3 能量计算
```rust
let mut current_energy = 0.0f32;
for i in 0..n_sc {
    current_energy += amplitudes[i] * amplitudes[i];  // 能量 = 幅度平方和
}
let ratio = current_energy / self.baseline_energy;
if ratio > MAX_ENERGY_RATIO {
    anomaly = true;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── src/
│   ├── adversarial.rs          # 本模块
│   ├── lib.rs                  # 模块导出和 FFI 绑定
│   ├── gesture.rs              # 手势检测 (协同使用)
│   ├── coherence.rs            # 相干性监测 (协同使用)
│   └── ...
├── tests/
│   └── vendor_modules_test.rs  # 集成测试
└── Cargo.toml                  # 依赖配置
```

### 4.2 关键代码路径

#### 4.2.1 初始化路径
```rust
// adversarial.rs:58-72
impl AnomalyDetector {
    pub const fn new() -> Self {
        Self {
            prev_phases: [0.0; MAX_SC],
            baseline_amp: [0.0; MAX_SC],
            baseline_energy: 0.0,
            baseline_count: 0,
            baseline_sum: [0.0; MAX_SC],
            baseline_energy_sum: 0.0,
            calibrated: false,
            phase_initialized: false,
            cooldown: 0,
            anomaly_count: 0,
        }
    }
}
```

#### 4.2.2 主处理路径
```rust
// adversarial.rs:75-176
pub fn process_frame(&mut self, phases: &[f32], amplitudes: &[f32]) -> bool
```

#### 4.2.3 在 lib.rs 中的集成
```rust
// lib.rs:585-606
#[cfg(feature = "default-pipeline")]
struct CombinedState {
    gesture: gesture::GestureDetector,
    coherence: coherence::CoherenceMonitor,
    adversarial: adversarial::AnomalyDetector,  // 集成点
    frame_count: u32,
}

// lib.rs:645-648
if state.adversarial.process_frame(&phases[..max_sc], &amps[..max_sc]) {
    emit(event_types::ANOMALY_DETECTED, 1.0);
}
```

### 4.3 测试覆盖
```rust
// adversarial.rs:184-307 (内联测试)
#[cfg(test)]
mod tests {
    #[test]
    fn test_anomaly_detector_init() { ... }
    #[test]
    fn test_calibration_phase() { ... }
    #[test]
    fn test_normal_signal_no_anomaly() { ... }
    #[test]
    fn test_phase_jump_detection() { ... }
    #[test]
    fn test_amplitude_flatline_detection() { ... }
    #[test]
    fn test_energy_spike_detection() { ... }
    #[test]
    fn test_cooldown_prevents_flood() { ... }
}
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 版本 |
|------|------|------|
| libm | no_std 环境下浮点数学函数 | 0.2 |

### 5.2 宿主 API 交互
通过 `lib.rs` 中的 FFI 绑定间接交互:
```rust
// lib.rs:146-184
#[cfg(target_arch = "wasm32")]
#[link(wasm_import_module = "csi")]
extern "C" {
    pub fn host_get_phase(subcarrier: i32) -> f32;
    pub fn host_get_amplitude(subcarrier: i32) -> f32;
    pub fn host_emit_event(event_type: i32, value: f32);
    // ...
}
```

### 5.3 事件输出
- **事件类型**: `ANOMALY_DETECTED` (lib.rs:210)
- **事件 ID**: 3
- **触发条件**: 检测到异常且冷却完成

### 5.4 与其他模块关系
```
adversarial.rs
├── 输入: phases[], amplitudes[] (来自 host CSI 数据)
├── 协同: gesture.rs (共享 CSI 数据)
├── 协同: coherence.rs (共享相位数据)
└── 输出: ANOMALY_DETECTED 事件
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 静态可变状态风险
```rust
// lib.rs:586
static mut STATE: CombinedState = CombinedState::new();
```
- **风险**: 使用 `static mut` 可能导致数据竞争
- **缓解**: 在单线程 WASM 环境中相对安全，但需确保原子性访问

#### 6.1.2 校准阶段脆弱性
- **风险**: 前 100 帧校准期间不检测异常，攻击者可能在此期间注入恶意基线
- **缓解**: 建议在生产环境中使用预校准的基线值

#### 6.1.3 阈值固定问题
- **风险**: `PHASE_JUMP_THRESHOLD = 2.5` 是固定值，可能不适应所有环境
- **缓解**: 考虑自适应阈值或环境特定的配置

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| n_sc < 2 | 正常处理，但检测精度降低 |
| baseline_energy = 0 | 能量比率检测跳过 |
| 连续异常 | 20 帧冷却期内不重复报告 |
| 极端相位值 | 使用 libm::fabsf 处理，可能溢出 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **自适应阈值**: 根据环境噪声动态调整检测阈值
2. **多基线支持**: 支持多时段基线（白天/夜晚）
3. **异常分类**: 区分干扰、故障和攻击类型

#### 6.3.2 长期改进
1. **机器学习集成**: 使用轻量级模型进行异常分类
2. **时间序列分析**: 引入 LSTM 或类似结构检测时序异常
3. **分布式检测**: 多节点协同检测网络级攻击

#### 6.3.3 代码优化
```rust
// 建议: 使用 const generic 替代硬编码 MAX_SC
pub struct AnomalyDetector<const N: usize = 32> {
    prev_phases: [f32; N],
    // ...
}

// 建议: 添加配置结构体
pub struct DetectorConfig {
    phase_jump_threshold: f32,
    min_amplitude_variance: f32,
    max_energy_ratio: f32,
    // ...
}
```

### 6.4 性能特征
- **时间复杂度**: O(n_sc) 每帧，n_sc ≤ 32
- **空间复杂度**: O(MAX_SC) ≈ 128 字节
- **WASM 预算**: < 5ms 每帧 (ESP32-S3)
- **基准测试**: 建议添加 criterion 基准测试

---

## 7. 参考文档

- [ADR-040] Tier 3 WASM Edge Architecture
- [ADR-041] AI Security Module Specification
- ESP32-S3 Technical Reference Manual
- IEEE 802.11 CSI Measurement Guidelines
