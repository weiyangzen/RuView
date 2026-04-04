# exo_plant_growth.rs 研究文档

## 场景与职责

本模块实现**植物生长与叶片运动检测器**，从WiFi CSI微扰动中检测植物生长、叶片昼夜运动、萎蔫和浇水事件。作为 ADR-041 规范下的"异域/研究"类别模块（事件 ID 640-643），它利用植物引起的极缓慢、单调的CSI幅度漂移（生长）和昼夜相位振荡（叶片运动）特征，在无人环境下监测植物健康状态。

### 核心应用场景
- **智能农业监测**：无接触监测作物生长状态
- **室内植物护理**：检测植物需水、萎蔫状态
- **植物学研究**：量化植物昼夜节律（circadian rhythm）
- **精准灌溉系统**：触发自动浇水事件

---

## 功能点目的

### 1. 生长速率检测（Growth Rate）
- **目的**：检测植物生长引起的CSI幅度缓慢单调漂移
- **原理**：新叶面积增加会拦截更多RF能量，导致幅度下降约0.01 dB/小时
- **方法**：
  - 使用极慢速EWMA（`BASELINE_ALPHA = 0.0001`）建立多小时基线
  - 每100帧（5秒@20Hz）计算基线漂移
  - 当漂移超过阈值（`GROWTH_THRESHOLD = 0.005`）时报告

### 2. 昼夜相位检测（Circadian Phase）
- **目的**：检测叶片昼夜运动引起的24小时相位振荡
- **原理**：nyctinastic叶片运动（夜间叶片折叠）导致相位基线变化
- **方法**：
  - 跟踪相位EWMA的峰值-谷值在滚动窗口内
  - 窗口大小：50帧（2.5秒）
  - 归一化振荡幅度到[0, 1]范围输出

### 3. 萎蔫检测（Wilting Detection）
- **目的**：检测植物脱水萎蔫状态
- **特征签名**：
  - 幅度突然上升（水分减少→吸收减少）
  - 相位方差显著下降（叶片静止）
- **判定条件**：
  - 多数子载波组（≥4/8）幅度上升超过阈值（`WILT_RISE_THRESHOLD = 0.10`）
  - 相位方差下降到基线的一半以下

### 4. 浇水事件检测（Watering Event）
- **目的**：检测植物被浇水的事件
- **特征签名**：幅度突然下降（水分增加→吸收增加）
- **判定条件**：多数子载波组（≥4/8）短周期幅度低于基线超过阈值（`WATERING_DROP_THRESHOLD = 0.15`）

---

## 具体技术实现

### 关键数据结构

```rust
pub struct PlantGrowthDetector {
    // 每子载波组EWMA（8组）
    amp_baseline: [Ema; N_GROUPS],      // 慢速幅度基线（alpha=0.0001）
    amp_short: [Ema; N_GROUPS],         // 快速幅度跟踪（alpha=0.01）
    phase_baseline: [Ema; N_GROUPS],    // 慢速相位基线
    phase_var_ema: [Ema; N_GROUPS],     // 相位方差跟踪
    
    // 昼夜跟踪窗口
    phase_window: [[f32; DIURNAL_WINDOW]; N_GROUPS],  // 50点滚动窗口
    phase_window_idx: usize,            // 写入索引
    phase_window_fill: usize,           // 填充计数
    
    // 漂移计算
    prev_baseline_amp: [f32; N_GROUPS], // 上一次基线快照
    baseline_initialized: bool,         // 基线初始化标志
    
    // 计数器
    empty_frames: u32,                  // 空房间帧计数
    frame_count: u32,                   // 总帧计数
    drift_interval_count: u32,          // 漂移计算间隔计数
}
```

### 核心算法流程

#### 1. 房间占用检查 [line 182-185]
```rust
// 仅在人不在房间时累积数据
if presence != 0 {
    return &[];
}
```

#### 2. 子载波分组平均 [line 196-221]
```rust
let n_sc = min(amplitudes.len(), MAX_SC);  // 最多32个子载波
let subs_per = n_sc / N_GROUPS;            // 每组子载波数

for g in 0..N_GROUPS {
    let start = g * subs_per;
    let end = if g == N_GROUPS - 1 { n_sc } else { start + subs_per };
    group_amp[g] = mean(amplitudes[start..end]);
    group_phase[g] = mean(phases[start..end]);
    group_var[g] = mean(variance[start..end]);
}
```

#### 3. EWMA更新 [line 223-236]
```rust
for g in 0..N_GROUPS {
    self.amp_baseline[g].update(group_amp[g]);
    self.amp_short[g].update(group_amp[g]);
    self.phase_baseline[g].update(group_phase[g]);
    self.phase_var_ema[g].update(group_var[g]);
    
    // 更新昼夜跟踪窗口
    self.phase_window[g][self.phase_window_idx] = self.phase_baseline[g].value;
}
self.phase_window_idx = (self.phase_window_idx + 1) % DIURNAL_WINDOW;
```

#### 4. 基线初始化 [line 244-251]
```rust
if !self.baseline_initialized && self.empty_frames >= MIN_EMPTY_FRAMES {
    for g in 0..N_GROUPS {
        self.prev_baseline_amp[g] = self.amp_baseline[g].value;
    }
    self.baseline_initialized = true;
}
```

#### 5. 生长速率检测 [line 255-272]
```rust
if self.drift_interval_count >= 100 {  // 每100帧（5秒）
    let mut total_drift = 0.0f32;
    for g in 0..N_GROUPS {
        let drift = self.amp_baseline[g].value - self.prev_baseline_amp[g];
        total_drift += drift;
        self.prev_baseline_amp[g] = self.amp_baseline[g].value;
    }
    let avg_drift = total_drift / N_GROUPS as f32;
    
    if fabsf(avg_drift) > GROWTH_THRESHOLD {
        emit(EVENT_GROWTH_RATE, avg_drift);
    }
}
```

#### 6. 昼夜相位检测 [line 274-296]
```rust
if self.phase_window_fill >= DIURNAL_WINDOW {
    let mut total_osc = 0.0f32;
    for g in 0..N_GROUPS {
        let (min_v, max_v) = find_min_max(&self.phase_window[g]);
        total_osc += max_v - min_v;
    }
    let avg_osc = total_osc / N_GROUPS as f32;
    if avg_osc > CIRCADIAN_MIN_MAGNITUDE {
        let normalized = min(avg_osc, 1.0);
        emit(EVENT_CIRCADIAN_PHASE, normalized);
    }
}
```

#### 7. 萎蔫检测 [line 298-323]
```rust
{
    let mut amp_rise_count = 0u8;
    let mut var_drop_count = 0u8;
    
    for g in 0..N_GROUPS {
        let rise = self.amp_short[g].value - self.amp_baseline[g].value;
        if rise > WILT_RISE_THRESHOLD {
            amp_rise_count += 1;
        }
        if self.phase_var_ema[g].value < self.amp_baseline[g].value * WILT_VARIANCE_FACTOR
            && self.phase_var_ema[g].value < 0.1 {
            var_drop_count += 1;
        }
    }
    
    // 需要多数组同意（≥4/8幅度上升，≥2方差下降）
    if amp_rise_count >= (N_GROUPS / 2) as u8 && var_drop_count >= 2 {
        emit(EVENT_WILT_DETECTED, 1.0);
    }
}
```

#### 8. 浇水事件检测 [line 325-341]
```rust
{
    let mut drop_count = 0u8;
    for g in 0..N_GROUPS {
        let drop = self.amp_baseline[g].value - self.amp_short[g].value;
        if drop > WATERING_DROP_THRESHOLD {
            drop_count += 1;
        }
    }
    if drop_count >= (N_GROUPS / 2) as u8 {
        emit(EVENT_WATERING_EVENT, 1.0);
    }
}
```

### 事件输出

| 事件ID | 名称 | 值范围 | 说明 |
|--------|------|--------|------|
| 640 | GROWTH_RATE | 任意f32 | 幅度漂移率（标量单位/小时） |
| 641 | CIRCADIAN_PHASE | [0, 1] | 昼夜振荡幅度 |
| 642 | WILT_DETECTED | 0或1 | 萎蔫检测标志 |
| 643 | WATERING_EVENT | 0或1 | 浇水事件标志 |

---

## 关键代码路径与文件引用

### 文件内关键路径

```
process_frame() [line 170]
├── 占用检查 [line 182-185]
├── 子载波分组 [line 196-221]
├── EWMA更新 [line 223-236]
├── 基线初始化 [line 244-251]
├── 生长检测 [line 255-272]
├── 昼夜检测 [line 274-296]
├── 萎蔫检测 [line 298-323]
├── 浇水检测 [line 325-341]
└── 事件返回 [line 343]

empty_frames() [line 347]        // 空房间帧数查询
frame_count() [line 352]         // 总帧数查询
is_calibrated() [line 357]       // 校准状态查询
reset() [line 362]               // 状态重置
```

### 关键常量定义 [line 45-81]

```rust
const N_GROUPS: usize = 8;                // 子载波组数
const MAX_SC: usize = 32;                 // 最大子载波数
const BASELINE_ALPHA: f32 = 0.0001;       // 基线EWMA因子（极慢）
const SHORT_ALPHA: f32 = 0.01;            // 短期EWMA因子
const MIN_EMPTY_FRAMES: u32 = 200;        // 最小空房间帧（10秒）
const GROWTH_THRESHOLD: f32 = 0.005;      // 生长检测阈值
const WATERING_DROP_THRESHOLD: f32 = 0.15; // 浇水检测阈值
const WILT_RISE_THRESHOLD: f32 = 0.10;    // 萎蔫检测阈值
const WILT_VARIANCE_FACTOR: f32 = 0.5;    // 萎蔫方差因子
const DIURNAL_WINDOW: usize = 50;         // 昼夜窗口（2.5秒）
const CIRCADIAN_MIN_MAGNITUDE: f32 = 0.01; // 昼夜最小幅度
```

### EWMA半衰期计算

- **基线EWMA**（alpha=0.0001 @ 20Hz）：
  - 半衰期 ≈ ln(0.5) / ln(1-0.0001) ≈ 6931帧 ≈ 346秒 ≈ 5.8分钟
- **短期EWMA**（alpha=0.01 @ 20Hz）：
  - 半衰期 ≈ ln(0.5) / ln(0.99) ≈ 69帧 ≈ 3.5秒

---

## 依赖与外部交互

### 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `Ema` | `crate::vendor_common::Ema` | 8组多时间尺度EWMA平滑 |
| `fabsf` | `libm` | 绝对值计算 |

### 外部输入

| 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|
| `amplitudes` | `&[f32]` | CSI帧 | 每子载波幅度值 |
| `phases` | `&[f32]` | CSI帧 | 每子载波相位值 |
| `variance` | `&[f32]` | CSI帧 | 每子载波方差值 |
| `presence` | `i32` | Tier 2 DSP | 房间占用状态（0=空） |

### 外部输出

通过返回值 `&[(i32, f32)]` 返回事件元组数组。

---

## 风险、边界与改进建议

### 已知风险

1. **静态缓冲区不安全使用** [line 177]
   - 使用 `static mut EVENTS` 存储事件结果
   - **建议**：使用线程局部存储或调用方提供缓冲区

2. **presence参数依赖**
   - 完全依赖外部传入的presence状态
   - 如果presence检测有误，将累积错误数据
   - **建议**：添加内部运动一致性检查作为备用

3. **基线漂移累积误差**
   - 极慢速EWMA（alpha=0.0001）在长时间运行后可能累积浮点误差
   - **建议**：定期（如每24小时）重置或重新校准基线

4. **多植物区分困难**
   - 当前无法区分多株植物的不同状态
   - **建议**：结合空间定位信息区分不同植物

### 边界条件

| 边界 | 处理 | 代码位置 |
|------|------|----------|
| 房间有人 | 立即返回空数组 | line 182-185 |
| 子载波不足 | 返回空数组 | line 190-192 |
| 空房间帧不足 | 返回空数组 | line 239-241 |
| 基线未初始化 | 初始化后返回 | line 244-251 |

### 性能特征

- **时间复杂度**：O(N_GROUPS × DIURNAL_WINDOW) ≈ O(400) 每帧
- **空间复杂度**：O(N_GROUPS × DIURNAL_WINDOW) ≈ 400 floats
- **预算等级**：L（轻量，< 2ms）

### 改进建议

1. **自适应阈值**
   - 当前使用固定阈值，可根据环境噪声自适应调整
   - 使用统计方法（如3-sigma）动态设置阈值

2. **长期趋势分析**
   - 添加多日生长趋势存储和分析
   - 预测植物未来生长状态

3. **多模态融合**
   - 结合温度、湿度传感器数据提高检测精度
   - 使用环境光数据辅助昼夜节律检测

4. **植物类型识别**
   - 不同植物有不同的CSI特征签名
   - 添加机器学习分类器识别植物类型

5. **异常事件日志**
   - 记录所有检测事件的时间戳和特征
   - 支持事后分析和模式发现

### 测试覆盖

模块包含11个单元测试，覆盖：
- 构造函数和初始状态
- 占用状态阻止数据累积
- 子载波数量不足处理
- 空房间数据累积
- 校准流程
- 稳定信号不产生误报
- 浇水事件检测
- 重置功能

测试文件位置：内联测试模块 `[line 369-489]`
