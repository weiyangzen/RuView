# sec_weapon_detect.rs 深度研究文档

## 1. 场景与职责

### 1.1 业务场景
`sec_weapon_detect.rs` 实现**隐藏金属物品检测**模块，属于 ADR-041 Category 2 Security（安全与防护）类别。该模块通过分析 WiFi CSI 多径信号特征，尝试检测人员携带的隐藏金属物品：
- **安检辅助**: 公共场所（车站、机场、商场）的初步筛查
- **学校安全**: 检测学生是否携带危险物品
- **活动安保**: 大型集会、演唱会的安全检查
- **边境管控**: 辅助检测走私金属物品

### 1.2 核心职责
- **金属异常检测**: 识别携带金属物品的人员
- **武器级别告警**: 区分一般金属物品和高反射率物品
- **自动校准**: 学习环境基线，适应不同部署场景
- **校准漂移检测**: 检测环境变化并提示重新校准

### 1.3 事件定义（220系列）
| 事件ID | 事件名称 | 说明 | 值含义 |
|--------|----------|------|--------|
| 220 | METAL_ANOMALY | 金属异常 | 幅度/相位方差比率 |
| 221 | WEAPON_ALERT | 武器告警 | 幅度/相位方差比率 |
| 222 | CALIBRATION_NEEDED | 需要校准 | 基线漂移程度 |

### 1.4 研究级声明
> **注意**: 该模块标记为 "research-grade and experimental"，需要针对每个部署环境进行校准，不应作为唯一的安全检测手段。

---

## 2. 功能点目的

### 2.1 检测原理

基于金属与人体组织对 RF 信号的不同反射特性：

| 特性 | 金属 | 人体组织 |
|------|------|----------|
| RF 反射率 | 高（镜面反射） | 中（漫反射） |
| 幅度变化 | 剧烈 | 温和 |
| 相位变化 | 小 | 中等 |
| 幅度/相位比率 | 高 | 低 |

**核心指标**: `ratio = amplitude_variance / phase_variance`
- 高比率 → 可能存在金属物品
- 极高比率 → 可能是大型金属物品（武器）

### 2.2 双阈值检测

| 级别 | 阈值 | 说明 |
|------|------|------|
| Metal Anomaly | ratio > 4.0 | 检测到金属特征 |
| Weapon Alert | ratio > 8.0 | 检测到高反射率物品 |

### 2.3 校准机制

**基线采集**（空房间，100帧=5秒）：
- 记录每个子载波的幅度方差基线
- 记录每个子载波的相位方差基线

**运行时比较**:
- 计算当前幅度/相位方差比率
- 与基线比较，检测异常

### 2.4 关键阈值参数

| 参数 | 值 | 说明 |
|------|-----|------|
| BASELINE_FRAMES | 100 | 校准帧数（5秒@20Hz）|
| METAL_RATIO_THRESH | 4.0 | 金属检测阈值 |
| WEAPON_RATIO_THRESH | 8.0 | 武器检测阈值 |
| MIN_MOTION_ENERGY | 0.5 | 最小运动能量 |
| MIN_PRESENCE | 1 | 最小 presence |
| METAL_DEBOUNCE | 4 帧 | 金属检测防抖 |
| WEAPON_DEBOUNCE | 6 帧 | 武器检测防抖 |
| COOLDOWN | 60 帧 (3秒) | 事件冷却期 |
| RECALIB_DRIFT_THRESH | 3.0 | 重新校准阈值 |

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// 武器检测器
pub struct WeaponDetector {
    // 基线统计
    baseline_amp_var: [f32; 32],     // 幅度方差基线
    baseline_phase_var: [f32; 32],   // 相位方差基线
    
    // 校准累加器
    cal_amp_sum: [f32; 32],          // 幅度和
    cal_amp_sq_sum: [f32; 32],       // 幅度平方和
    cal_phase_sum: [f32; 32],        // 相位和
    cal_phase_sq_sum: [f32; 32],     // 相位平方和
    cal_count: u32,                  // 校准计数
    calibrated: bool,                // 校准完成标志
    
    // 运行统计（Welford 在线算法）
    run_amp_mean: [f32; 32],         // 幅度均值
    run_amp_m2: [f32; 32],           // 幅度 M2（用于方差）
    run_phase_mean: [f32; 32],       // 相位均值
    run_phase_m2: [f32; 32],         // 相位 M2
    run_count: u32,                  // 运行计数
    
    // 防抖和冷却
    metal_run: u8,                   // 金属检测连续帧
    weapon_run: u8,                  // 武器检测连续帧
    cd_metal: u16,                   // 金属事件冷却
    cd_weapon: u16,                  // 武器事件冷却
    cd_recalib: u16,                 // 校准提示冷却
    frame_count: u32,                // 总帧计数
}
```

### 3.2 关键流程

#### 3.2.1 主处理流程（process_frame）
```rust
pub fn process_frame(
    &mut self,
    phases: &[f32],          // 子载波相位
    amplitudes: &[f32],      // 子载波幅度
    variance: &[f32],        // 方差（未使用）
    motion_energy: f32,      // 运动能量
    presence: i32,           // 人员存在
) -> &[(i32, f32)]
```

**处理步骤**：
1. 验证输入长度（至少 2 个子载波）
2. 更新冷却计数器
3. 执行校准（如未完成）
4. 更新 Welford 运行统计
5. 检查 presence 和 motion
6. 计算幅度/相位方差比率
7. 检测校准漂移
8. 执行金属和武器检测
9. 返回事件数组

#### 3.2.2 校准阶段

```rust
if !self.calibrated {
    for i in 0..n_sc {
        self.cal_amp_sum[i] += amplitudes[i];
        self.cal_amp_sq_sum[i] += amplitudes[i] * amplitudes[i];
        self.cal_phase_sum[i] += phases[i];
        self.cal_phase_sq_sum[i] += phases[i] * phases[i];
    }
    self.cal_count += 1;
    
    if self.cal_count >= BASELINE_FRAMES {
        let n = self.cal_count as f32;
        for i in 0..n_sc {
            let amp_mean = self.cal_amp_sum[i] / n;
            self.baseline_amp_var[i] = 
                (self.cal_amp_sq_sum[i] / n - amp_mean * amp_mean).max(0.001);
            
            let phase_mean = self.cal_phase_sum[i] / n;
            self.baseline_phase_var[i] = 
                (self.cal_phase_sq_sum[i] / n - phase_mean * phase_mean).max(0.001);
        }
        self.calibrated = true;
    }
    return &[];
}
```

#### 3.2.3 Welford 在线统计

```rust
self.run_count += 1;
let rc = self.run_count as f32;

for i in 0..n_sc {
    // 幅度 Welford
    let delta_a = amplitudes[i] - self.run_amp_mean[i];
    self.run_amp_mean[i] += delta_a / rc;
    let delta2_a = amplitudes[i] - self.run_amp_mean[i];
    self.run_amp_m2[i] += delta_a * delta2_a;
    
    // 相位 Welford
    let delta_p = phases[i] - self.run_phase_mean[i];
    self.run_phase_mean[i] += delta_p / rc;
    let delta2_p = phases[i] - self.run_phase_mean[i];
    self.run_phase_m2[i] += delta_p * delta2_p;
}
```

**Welford 算法优势**：
- 单遍计算，O(1) 空间
- 数值稳定性好
- 适合流式数据

#### 3.2.4 方差比率计算

```rust
let mut ratio_sum = 0.0f32;
let mut valid_sc = 0u32;
let mut max_drift = 0.0f32;

for i in 0..n_sc {
    // 计算当前方差
    let amp_var = self.run_amp_m2[i] / (self.run_count as f32 - 1.0);
    let phase_var = self.run_phase_m2[i] / (self.run_count as f32 - 1.0);
    
    if phase_var > 0.0001 {
        let ratio = amp_var / phase_var;
        ratio_sum += ratio;
        valid_sc += 1;
    }
    
    // 检查校准漂移
    let drift = if self.baseline_amp_var[i] > 0.0001 {
        fabsf(amp_var - self.baseline_amp_var[i]) / self.baseline_amp_var[i]
    } else { 0.0 };
    if drift > max_drift { max_drift = drift; }
}

let mean_ratio = ratio_sum / valid_sc as f32;
```

#### 3.2.5 检测逻辑

**校准漂移检测**：
```rust
if max_drift > RECALIB_DRIFT_THRESH && self.cd_recalib == 0 {
    EVENTS[ne] = (EVENT_CALIBRATION_NEEDED, max_drift);
    self.cd_recalib = COOLDOWN * 5;  // 较少触发
}
```

**金属检测**：
```rust
if mean_ratio > METAL_RATIO_THRESH {
    self.metal_run = self.metal_run.saturating_add(1);
} else {
    self.metal_run = self.metal_run.saturating_sub(1);
}

if self.metal_run >= METAL_DEBOUNCE && self.cd_metal == 0 {
    EVENTS[ne] = (EVENT_METAL_ANOMALY, mean_ratio);
    self.cd_metal = COOLDOWN;
}
```

**武器检测**：
```rust
if mean_ratio > WEAPON_RATIO_THRESH {
    self.weapon_run = self.weapon_run.saturating_add(1);
} else {
    self.weapon_run = self.weapon_run.saturating_sub(1);
}

if self.weapon_run >= WEAPON_DEBOUNCE && self.cd_weapon == 0 {
    EVENTS[ne] = (EVENT_WEAPON_ALERT, mean_ratio);
    self.cd_weapon = COOLDOWN;
}
```

### 3.3 运行统计重置

当无人时定期重置运行统计：
```rust
if presence < MIN_PRESENCE || motion_energy < MIN_MOTION_ENERGY {
    // 重置防抖计数
    self.metal_run = 0;
    self.weapon_run = 0;
    
    // 定期重置运行统计
    if self.run_count > 200 {
        self.run_count = 0;
        for i in 0..MAX_SC {
            self.run_amp_mean[i] = 0.0;
            self.run_amp_m2[i] = 0.0;
            self.run_phase_mean[i] = 0.0;
            self.run_phase_m2[i] = 0.0;
        }
    }
    return &[];
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/
├── sec_weapon_detect.rs        # 本文件
├── lib.rs                      # 事件类型常量定义
└── vendor_common.rs            # WelfordStats（类似实现）
```

### 4.2 关键代码片段

**事件定义**（行46-48）：
```rust
pub const EVENT_METAL_ANOMALY: i32 = 220;
pub const EVENT_WEAPON_ALERT: i32 = 221;
pub const EVENT_CALIBRATION_NEEDED: i32 = 222;
```

**阈值常量**（行25-44）：
```rust
const METAL_RATIO_THRESH: f32 = 4.0;
const WEAPON_RATIO_THRESH: f32 = 8.0;
const MIN_MOTION_ENERGY: f32 = 0.5;
const METAL_DEBOUNCE: u8 = 4;
const WEAPON_DEBOUNCE: u8 = 6;
const RECALIB_DRIFT_THRESH: f32 = 3.0;
```

**Welford 更新**（行159-174）：
- 幅度和相位分别计算
- 在线更新均值和 M2

**检测优先级**（行250-262）：
- Weapon Alert 和 Metal Anomaly 可独立触发
- 无显式优先级，都满足条件时都会触发

### 4.3 测试覆盖
测试模块（行271-419）包含8个测试用例：
- `test_init`: 初始化状态
- `test_calibration_completes`: 校准完成
- `test_no_detection_without_presence`: 无人不检测
- `test_metal_anomaly_detection`: 金属检测
- `test_normal_person_no_metal_alert`: 正常人无告警
- `test_calibration_needed_on_drift`: 漂移检测
- `test_too_few_subcarriers`: 子载波不足处理

---

## 5. 依赖与外部交互

### 5.1 外部依赖
| 依赖 | 用途 | 条件 |
|------|------|------|
| libm::fabsf | 绝对值 | no_std |
| libm::sqrtf | 平方根（预留）| no_std |

### 5.2 外部输入（Host API）
模块期望从 ESP32 主机接收 CSI 数据：
- `phases`: 子载波相位数组
- `amplitudes`: 子载波幅度数组
- `variance`: 方差数组（当前未使用）
- `motion_energy`: 运动能量
- `presence`: 人员存在标志

### 5.3 与 vendor_common 的关系
`vendor_common.rs` 提供了 `WelfordStats` 结构，但本模块选择内联实现：
- 需要同时跟踪幅度和相位
- 需要数组形式的统计（每子载波独立）
- 内联实现减少函数调用开销

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 研究级限制
- **风险**: 模块明确标记为实验性
- **影响**: 不应作为唯一安全手段
- **原因**: WiFi CSI 金属检测受多径、环境、人体姿态影响大

#### 6.1.2 误报来源
| 来源 | 原因 | 缓解 |
|------|------|------|
| 手机/钥匙 | 小型金属物品 | 阈值调整 |
| 金属眼镜/腰带 | 随身金属配件 | 机器学习分类 |
| 环境变化 | 家具移动、门开关 | 自动重新校准 |
| 多人重叠 | 信号复杂叠加 | 人数估计辅助 |

#### 6.1.3 漏报风险
- **薄型武器**: 如陶瓷刀、塑料武器无法检测
- **屏蔽**: 金属被其他物体屏蔽
- **姿态**: 特定持物姿态可能降低反射

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 子载波 < 2 | 返回空数组 |
| run_count < 4 | 方差计算前返回空数组 |
| phase_var < 0.0001 | 跳过该子载波（避免除零）|
| presence = 0 | 重置统计，返回空数组 |
| motion < 0.5 | 重置统计，返回空数组 |

### 6.3 改进建议

#### 6.3.1 机器学习分类
```rust
// 使用轻量级分类器区分金属类型
pub struct MetalClassifier {
    weights: [f32; FEATURE_DIM],
}

impl MetalClassifier {
    pub fn classify(&self, features: &[f32]) -> MetalType {
        // 区分手机、钥匙、武器等
    }
}
```

#### 6.3.2 多频段分析
```rust
// 利用多个 WiFi 频段（2.4GHz, 5GHz）
pub struct MultiBandDetector {
    detectors: [WeaponDetector; N_BANDS],
}
```

#### 6.3.3 姿态估计辅助
```rust
// 结合人体姿态估计，判断手持物品位置
pub fn set_body_pose(&mut self, pose: &BodyPose) { ... }
```

#### 6.3.4 自适应阈值
```rust
// 基于历史数据自动调整阈值
pub fn adapt_thresholds(&mut self, history: &DetectionHistory) {
    let fp_rate = history.false_positive_rate();
    if fp_rate > 0.1 {
        self.metal_ratio_thresh *= 1.1;  // 提高阈值
    }
}
```

#### 6.3.5 融合检测
```rust
// 与其他传感器（金属探测门、X光）融合
pub fn fuse_detection(&mut self, other: &SensorReading) -> FusedResult { ... }
```

#### 6.3.6 持续学习
```rust
// 在线学习正常模式
pub fn update_normal_model(&mut self, sample: &CSISample) { ... }
```

### 6.4 性能特征
- **时间复杂度**: O(MAX_SC) = O(32) 每帧
- **空间复杂度**: 
  - 基线: 2 × 32 × 4B = 256B
  - 运行统计: 4 × 32 × 4B = 512B
  - 总计: < 1KB
- **校准延迟**: 5秒
- **预算符合性**: S (<5ms)，符合要求

---

## 7. 相关文档与参考

- **ADR-041**: Category 2 Security 模块规范
- **lib.rs**: 事件类型常量（METAL_ANOMALY = 220 等）
- **vendor_common.rs**: WelfordStats 实现参考
- **Welford's Algorithm**: 在线方差计算算法
- **WiFi CSI Sensing**: 无线感知理论基础
- **Metal Detection**: 电磁感应金属检测原理
