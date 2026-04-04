# med_cardiac_arrhythmia.rs 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
本模块是 **ADR-041 Category 1 Medical** 类别的核心组件，专门用于在 ESP32-S3 边缘设备上实时检测心律失常。作为 WiFi-DensePose WASM Edge 子系统的一部分，它通过分析主机 CSI (Channel State Information) 管道提供的心率数据，实现医疗级的心律异常监测。

### 1.2 应用场景
- **远程患者监护**：在家庭或养老机构中持续监测患者心脏健康
- **睡眠监测**：夜间心率变异性分析
- **运动康复**：运动时心率异常检测
- **急救预警**：实时检测危险心律，触发紧急响应

### 1.3 核心职责
1. 实时监测心率 BPM (Beats Per Minute)
2. 检测四种关键心律异常事件
3. 通过 EMA (指数移动平均) 跟踪心率趋势
4. 计算 HRV (心率变异性) 指标 RMSSD
5. 防止事件洪泛的冷却机制

---

## 2. 功能点目的

### 2.1 检测事件类型

| 事件ID | 事件名称 | 触发条件 | 临床意义 |
|--------|----------|----------|----------|
| 110 | TACHYCARDIA | 持续 HR > 100 BPM 超过10秒 | 心动过速，可能指示应激、发热或心脏疾病 |
| 111 | BRADYCARDIA | 持续 HR < 50 BPM 超过10秒 | 心动过缓，可能指示窦房结功能障碍 |
| 112 | MISSED_BEAT | HR 突然下降 > 30% 低于运行平均值 | 漏搏检测，可能指示传导阻滞 |
| 113 | HRV_ANOMALY | RMSSD 超出 10-120ms 正常范围 | 心率变异性异常，自主神经功能指标 |

### 2.2 设计约束
- **预算**: S (< 5ms) - 每帧处理时间必须小于5毫秒
- **频率**: ~1 Hz - 与主机定时器同步
- **内存**: 使用固定大小的环形缓冲区，无堆分配
- **兼容性**: 支持 `no_std` 环境，可在 WASM 中运行

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
pub struct CardiacArrhythmiaDetector {
    hr_ema: f32,                    // EMA心率跟踪
    ema_init: bool,                 // EMA初始化标志
    rr_diffs: [f32; HRV_WINDOW],    // RR间期差值环形缓冲区 (30秒)
    rr_idx: usize,                  // 缓冲区索引
    rr_len: usize,                  // 有效数据长度
    prev_hr: f32,                   // 上一帧心率
    prev_hr_init: bool,             // 前一帧初始化标志
    tachy_count: u8,                // 心动过速持续计数
    brady_count: u8,                // 心动过缓持续计数
    cd_tachy: u16,                  // 心动过速冷却计数
    cd_brady: u16,                  // 心动过缓冷却计数
    cd_missed: u16,                 // 漏搏冷却计数
    cd_hrv: u16,                    // HRV异常冷却计数
    frame_count: u32,               // 帧计数器
}
```

### 3.2 关键常量定义

```rust
const TACHY_THRESH: f32 = 100.0;        // 心动过速阈值 (BPM)
const BRADY_THRESH: f32 = 50.0;         // 心动过缓阈值 (BPM)
const SUSTAINED_SECS: u8 = 10;          // 持续检测秒数
const MISSED_BEAT_DROP: f32 = 0.30;     // 漏搏检测阈值 (30%下降)
const HRV_WINDOW: usize = 30;           // HRV计算窗口 (30秒)
const RMSSD_LOW: f32 = 10.0;            // RMSSD正常下限 (ms)
const RMSSD_HIGH: f32 = 120.0;          // RMSSD正常上限 (ms)
const EMA_ALPHA: f32 = 0.1;             // EMA平滑系数
const COOLDOWN_SECS: u16 = 30;          // 事件冷却时间 (秒)
```

### 3.3 核心处理流程

#### 3.3.1 主处理函数 `process_frame`

```
process_frame(hr_bpm: f32, _phase: f32) -> &[(i32, f32)]
```

处理流程：
1. **帧计数递增** - 跟踪处理帧数
2. **冷却递减** - 所有冷却计数器减1 (使用 saturating_sub 防止下溢)
3. **输入验证** - 检查 NaN 和无效值 (`!(hr_bpm >= 1.0)`)
4. **EMA更新** - 使用指数移动平均跟踪心率趋势
5. **RR差值更新** - 将心率差值存入环形缓冲区用于HRV计算
6. **事件检测** - 依次检测四种心律异常
7. **返回事件** - 返回静态事件数组切片

#### 3.3.2 EMA (指数移动平均) 实现

```rust
if !self.ema_init {
    self.hr_ema = hr_bpm;  // 首次初始化
    self.ema_init = true;
} else {
    self.hr_ema += EMA_ALPHA * (hr_bpm - self.hr_ema);  // EMA更新
}
```

EMA 用于平滑心率数据，减少瞬时波动对漏搏检测的影响。

#### 3.3.3 RR间期差值计算

```rust
if self.prev_hr_init {
    let diff = hr_bpm - self.prev_hr;           // 计算心率变化
    self.rr_diffs[self.rr_idx] = diff;          // 存入环形缓冲区
    self.rr_idx = (self.rr_idx + 1) % HRV_WINDOW;  // 循环索引
    if self.rr_len < HRV_WINDOW {
        self.rr_len += 1;
    }
}
self.prev_hr = hr_bpm;
self.prev_hr_init = true;
```

#### 3.3.4 RMSSD (均方根连续差值) 计算

```rust
fn compute_rmssd(&self) -> f32 {
    if self.rr_len < 2 { return 0.0; }
    
    let mut sum_sq = 0.0f32;
    for i in 0..self.rr_len {
        let d = self.rr_diffs[i];
        sum_sq += d * d;                        // 平方和
    }
    let msd = sum_sq / self.rr_len as f32;      // 均方
    
    // 从 BPM² 转换为近似毫秒等效
    // 在 60 BPM 时，1 BPM 变化 ≈ 16.7ms RR 变化，缩放因子 ~17
    sqrtf(msd) * 17.0
}
```

**注意**: 由于主机报告的是 BPM 而非毫秒 RR 间期，使用近似转换。

#### 3.3.5 事件检测逻辑

**心动过速检测**:
```rust
if hr_bpm > TACHY_THRESH {
    self.tachy_count = self.tachy_count.saturating_add(1);
    if self.tachy_count >= SUSTAINED_SECS && self.cd_tachy == 0 && n < 4 {
        EVENTS[n] = (EVENT_TACHYCARDIA, hr_bpm);
        n += 1;
        self.cd_tachy = COOLDOWN_SECS;  // 设置冷却
    }
} else {
    self.tachy_count = 0;  // 重置计数器
}
```

**漏搏检测**:
```rust
if self.ema_init && self.hr_ema > 1.0 {
    let drop_frac = (self.hr_ema - hr_bpm) / self.hr_ema;  // 计算下降比例
    if drop_frac > MISSED_BEAT_DROP && self.cd_missed == 0 && n < 4 {
        EVENTS[n] = (EVENT_MISSED_BEAT, hr_bpm);
        n += 1;
        self.cd_missed = COOLDOWN_SECS;
    }
}
```

### 3.4 静态事件缓冲区

```rust
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
```

使用静态缓冲区避免堆分配，符合 `no_std` 环境要求。最多可同时返回4个事件。

---

## 4. 关键代码路径与文件引用

### 4.1 文件位置
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/med_cardiac_arrhythmia.rs
```

### 4.2 模块导出
在 `lib.rs` 中导出：
```rust
// Category 1: Medical & Health (ADR-041, event IDs 100-199)
pub mod med_sleep_apnea;
pub mod med_cardiac_arrhythmia;  // 本模块
pub mod med_respiratory_distress;
pub mod med_gait_analysis;
pub mod med_seizure_detect;
```

### 4.3 关键函数路径

| 函数 | 行号 | 描述 |
|------|------|------|
| `CardiacArrhythmiaDetector::new` | 92-110 | 构造函数，初始化所有状态 |
| `process_frame` | 116-200 | 主处理函数，每帧调用 |
| `compute_rmssd` | 206-223 | HRV计算 |
| `hr_ema` | 226-228 | EMA心率getter |
| `frame_count` | 231-233 | 帧计数getter |

### 4.4 测试覆盖

测试模块位于文件底部 (行238-342)：
- `test_init` - 初始化测试
- `test_normal_hr_no_events` - 正常心率无事件
- `test_tachycardia_detection` - 心动过速检测
- `test_bradycardia_detection` - 心动过缓检测
- `test_missed_beat_detection` - 漏搏检测
- `test_hrv_anomaly_low_variability` - HRV低变异性检测
- `test_cooldown_prevents_flooding` - 冷却机制测试
- `test_ema_tracks_hr` - EMA跟踪测试

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```rust
#[cfg(not(feature = "std"))]
use libm::sqrtf;  // no_std 平方根

#[cfg(not(feature = "std"))]
use libm::fabsf;  // no_std 绝对值
```

### 5.2 主机 API 输入

本模块通过参数接收主机数据：
- `hr_bpm: f32` - 主机CSI管道报告的心率 (BPM)
- `_phase: f32` - 保留用于未来从CSI相位提取RR间期

### 5.3 事件输出

返回事件元组数组 `&[(i32, f32)]`，通过主机 `csi_emit_event` 导出函数发送到外部系统。

### 5.4 Cargo.toml 依赖

```toml
[dependencies]
libm = "0.2"  # no_std 数学函数
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 NaN 污染风险
**问题**: NaN 比较总是返回 false，可能污染 EMA 和 RMSSD 计算。
**缓解**: 代码使用 `!(hr_bpm >= 1.0)` 检查来捕获 NaN 和无效值。

#### 6.1.2 静态缓冲区不安全
**问题**: 使用 `static mut EVENTS` 和 `unsafe` 块。
**风险**: 虽然单线程 WASM 环境相对安全，但仍是潜在风险点。

#### 6.1.3 RMSSD 近似误差
**问题**: 使用 BPM 差值近似 RR 间期差值，与真实 RMSSD 有偏差。
**影响**: HRV_ANOMALY 检测的准确性可能受影响。

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| `hr_bpm < 1.0` 或 NaN | 立即返回空事件数组 |
| `rr_len < HRV_WINDOW` | 不触发 HRV_ANOMALY 检测 |
| 冷却期间 | 相同类型事件被抑制 |
| EMA 未初始化 | 漏搏检测被跳过 |

### 6.3 改进建议

#### 6.3.1 短期改进
1. **添加心率有效性范围检查**: 当前仅检查 `>= 1.0`，应添加上限 (如 < 300 BPM)
2. **RMSSD 计算优化**: 考虑使用更精确的 BPM 到毫秒转换
3. **事件优先级**: 当多个事件同时触发时，添加优先级排序

#### 6.3.2 中期改进
1. **自适应阈值**: 根据患者基线心率动态调整阈值
2. **年龄相关阈值**: 不同年龄组的心率正常范围不同
3. **事件关联**: 结合呼吸数据提高检测准确性

#### 6.3.3 长期改进
1. **机器学习模型**: 使用轻量级 ML 模型提高检测准确率
2. **多模态融合**: 结合加速度计、温度等传感器数据
3. **联邦学习**: 在保护隐私的前提下改进模型

### 6.4 性能优化建议

1. **循环展开**: `compute_rmssd` 中的循环可考虑展开
2. **SIMD优化**: 如果目标平台支持，可使用 SIMD 加速计算
3. **延迟计算**: RMSSD 可改为按需计算而非每帧计算

### 6.5 安全建议

1. **输入消毒**: 增加更多输入验证，防止异常值攻击
2. **资源限制**: 添加最大帧数限制，防止整数溢出
3. **审计日志**: 记录关键事件用于医疗审计

---

## 7. 相关文档与参考

- ADR-040: WASM Edge 架构决策记录
- ADR-041: 医疗模块分类与事件ID分配
- `lib.rs`: 模块集成和主机 API 定义
- `med_sleep_apnea.rs`: 相关医疗模块
- `med_respiratory_distress.rs`: 相关医疗模块
