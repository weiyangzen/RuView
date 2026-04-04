# Ghost Hunter WASM Module 研究文档

## 文件信息
- **目标文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/bin/ghost_hunter.rs`
- **所属 Crate**: `wifi-densepose-wasm-edge` v0.3.0
- **模块类型**: Standalone WASM Binary (Tier 3 Edge Module)
- **目标架构**: `wasm32-unknown-unknown`
- **执行环境**: ESP32-S3 with WASM3 Runtime
- **研究执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 部署场景

Ghost Hunter 是一个独立的 WASM 边缘模块，设计用于 ESP32-S3 设备的 WASM3 解释器中热加载执行。它属于 ADR-041 架构中的 **Exotic / Research** 类别（事件 ID 650-653），专门用于检测无人环境中的异常 RF 扰动。

**典型部署场景**:
- 空房间监控：当房间报告无人 (`presence == 0`) 时，检测任何异常的 CSI 变化
- RF 干扰调试：识别未解释的射频扰动来源
- 环境基线监测：建立并监控环境噪声基线，检测偏离
- 隐藏存在检测：识别可能逃避主检测器的静止隐藏人员（通过呼吸特征）

### 1.2 核心职责

| 职责 | 描述 |
|------|------|
| **异常检测** | 在无人状态下检测 CSI 方差超过噪声基线 3σ 的异常 |
| **分类识别** | 将异常分类为脉冲型、周期型、漂移型或随机型 |
| **隐藏存在检测** | 通过相位自相关检测 0.15-0.5 Hz 的呼吸特征 |
| **事件上报** | 通过 Host API 向 ESP32 固件发送事件 (Event ID 650-653) |
| **基线学习** | 自适应学习环境噪声基线（EWMA 平滑） |

---

## 2. 功能点目的

### 2.1 功能点清单

| 功能点 | 目的 | 事件 ID |
|--------|------|---------|
| `on_init` | WASM 模块加载时初始化，记录日志 | - |
| `on_frame` | 每帧 CSI 数据处理（~20 Hz），执行异常检测 | 650-653 |
| `on_timer` | 定时器回调（默认 1 秒），上报异常能量 | 650 |
| 异常分类 | 识别异常类型以辅助根因分析 | 651 |
| 隐藏呼吸检测 | 检测静止人员的微弱呼吸信号 | 652 |
| 漂移监测 | 检测环境参数的缓慢单调变化 | 653 |

### 2.2 异常分类定义

```rust
pub enum AnomalyClass {
    None = 0,       // 无异常
    Impulsive = 1,  // 脉冲型：短促瞬态（< 5 帧），如物体掉落
    Periodic = 2,   // 周期型：可检测周期性，如 HVAC、生物活动
    Drift = 3,      // 漂移型：缓慢单调变化，如温湿度变化
    Random = 4,     // 随机型：无规律扰动，如 EMI、干扰
}
```

### 2.3 事件定义

```rust
pub const EVENT_ANOMALY_DETECTED: i32 = 650;    // 异常能量 [0, 1]
pub const EVENT_ANOMALY_CLASS: i32 = 651;       // 分类 (1-4)
pub const EVENT_HIDDEN_PRESENCE: i32 = 652;     // 隐藏存在置信度 [0, 1]
pub const EVENT_ENVIRONMENTAL_DRIFT: i32 = 653; // 漂移幅度
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 GhostHunterDetector 结构体

```rust
pub struct GhostHunterDetector {
    // 噪声基线（每子载波组一个 EWMA）
    noise_floor: [Ema; N_GROUPS],           // 8 组
    
    // 异常能量缓冲区（用于历史分析）
    anomaly_buf: [CircularBuffer<64>; N_GROUPS],
    
    // 相位历史缓冲区（用于周期性检测）
    phase_buf: CircularBuffer<64>,          // 3.2 秒 @ 20Hz
    
    // 自相关计算缓冲区
    autocorr: [f32; MAX_LAG],               // 16 个滞后
    
    // 状态跟踪
    active_anomaly_frames: u32,             // 连续异常帧数
    drift_frames: u32,                      // 连续漂移帧数
    drift_sign_positive: bool,              // 漂移方向
    prev_agg_amp: f32,                      // 上一帧幅度
    prev_amp_initialized: bool,
    
    // 输出平滑
    anomaly_energy_ema: Ema,                // 异常能量平滑
    current_class: AnomalyClass,            // 当前分类
    hidden_presence_score: f32,             // 隐藏存在分数
    
    // 统计
    empty_frames: u32,                      // 空房间帧数
    frame_count: u32,                       // 总帧数
    phase_stats: WelfordStats,              // 相位统计
}
```

#### 3.1.2 关键常量

```rust
const N_GROUPS: usize = 8;                  // 子载波分组数
const MAX_SC: usize = 32;                   // 最大子载波数
const ANOMALY_BUF_LEN: usize = 64;          // 异常缓冲区长度
const PHASE_BUF_LEN: usize = 64;            // 相位缓冲区长度
const MAX_LAG: usize = 16;                  // 最大自相关滞后
const NOISE_ALPHA: f32 = 0.001;             // 噪声基线 EWMA α
const ANOMALY_SIGMA: f32 = 3.0;             // 异常阈值（3σ）
const IMPULSE_MAX_FRAMES: u32 = 5;          // 脉冲型最大帧数
const PERIOD_THRESHOLD: f32 = 0.4;          // 周期性检测阈值
const DRIFT_MIN_FRAMES: u32 = 30;           // 漂移检测最小帧数
const BREATHING_LAG_MIN: usize = 5;         // 呼吸检测最小滞后
const BREATHING_LAG_MAX: usize = 15;        // 呼吸检测最大滞后
const HIDDEN_PRESENCE_THRESHOLD: f32 = 0.3; // 隐藏存在阈值
const MIN_EMPTY_FRAMES: u32 = 40;           // 启动检测前最小空帧
const ANOMALY_ENERGY_ALPHA: f32 = 0.1;      // 异常能量平滑 α
```

### 3.2 关键流程

#### 3.2.1 帧处理流程 (`process_frame`)

```
1. 检查 presence：若 presence != 0，重置状态并返回
2. 数据验证：确保至少 8 个子载波
3. 子载波分组：将 32 个子载波分为 8 组，计算每组平均幅度/方差/相位
4. 噪声基线更新：使用 EWMA 更新每组的噪声基线
5. 异常能量计算：对超过 3σ 的方差计算过量能量
6. 相位历史更新：存储聚合相位用于周期性检测
7. 启动期检查：前 40 帧仅学习基线，不检测
8. 异常分类：
   - 脉冲型：0 < active_frames <= 5
   - 漂移型：drift_frames >= 30
   - 周期型：自相关检测通过
   - 随机型：active_frames > 5 且非周期
9. 隐藏呼吸检测：检查 5-15 滞后范围的自相关
10. 事件生成：根据检测结果返回 (event_id, value) 数组
```

#### 3.2.2 周期性检测算法 (`check_periodicity`)

```rust
fn check_periodicity(&mut self) -> bool {
    // 1. 确保足够数据（2 * MAX_LAG）
    if fill < MAX_LAG * 2 { return false; }
    
    // 2. 计算相位均值和方差（Welford）
    let phase_mean = self.phase_stats.mean();
    let phase_var = self.phase_stats.variance();
    
    // 3. 计算自相关（1-16 滞后）
    for lag in 1..=MAX_LAG {
        let pairs = fill - lag;
        let mut sum = 0.0;
        for t in 0..pairs {
            let a = self.phase_buf.get(t) - phase_mean;
            let b = self.phase_buf.get(t + lag) - phase_mean;
            sum += a * b;
        }
        self.autocorr[lag-1] = (sum / pairs as f32) / phase_var;
    }
    
    // 4. 检测峰值（> 0.4 且为局部最大值）
    for k in 2..MAX_LAG-1 {
        if autocorr[k] > autocorr[k-1] && 
           autocorr[k] > autocorr[k+1] && 
           autocorr[k] > PERIOD_THRESHOLD {
            return true;
        }
    }
    false
}
```

#### 3.2.3 隐藏呼吸检测 (`check_hidden_breathing`)

```rust
fn check_hidden_breathing(&self) -> f32 {
    // 仅在 5-15 滞后范围检查（对应约 0.4-2.0 Hz @ 20Hz）
    // 覆盖 24-120 BPM 范围，包括正常呼吸（15-30 BPM）
    let mut max_corr = 0.0;
    for lag in BREATHING_LAG_MIN..=BREATHING_LAG_MAX {
        // 计算该滞后的自相关
        let corr = calculate_autocorr_at_lag(lag);
        if corr > max_corr { max_corr = corr; }
    }
    clamp(max_corr, 0.0, 1.0)
}
```

### 3.3 Host API 协议

Ghost Hunter 通过 FFI 导入函数与 ESP32 固件交互：

```rust
#[link(wasm_import_module = "csi")]
extern "C" {
    // 数据获取
    pub fn host_get_phase(subcarrier: i32) -> f32;
    pub fn host_get_amplitude(subcarrier: i32) -> f32;
    pub fn host_get_variance(subcarrier: i32) -> f32;
    pub fn host_get_presence() -> i32;
    pub fn host_get_motion_energy() -> f32;
    
    // 事件输出
    pub fn host_emit_event(event_type: i32, value: f32);
    pub fn host_log(ptr: i32, len: i32);
}
```

### 3.4 WASM 导出接口

```rust
#[no_mangle]
pub extern "C" fn on_init() { ... }           // 模块初始化

#[no_mangle]
pub extern "C" fn on_frame(n_subcarriers: i32) { ... }  // 帧处理

#[no_mangle]
pub extern "C" fn on_timer() { ... }          // 定时器回调
```

---

## 4. 关键代码路径与文件引用

### 4.1 当前文件内部路径

```
ghost_hunter.rs
├── 模块文档注释 (lines 1-11)
├── 编译配置属性 (lines 12-13)
├── 条件导入 (lines 18-24)
├── 全局静态 DETECTOR (line 27)
├── 辅助函数
│   ├── log_str() (lines 32-34)
│   └── emit() (lines 37-39)
├── WASM 入口点
│   ├── on_init() (lines 44-48)
│   ├── on_frame() (lines 53-88)
│   └── on_timer() (lines 93-99)
└── 非 WASM main() (lines 103-108)
```

### 4.2 依赖文件引用

| 文件路径 | 用途 | 关键依赖 |
|----------|------|----------|
| `src/lib.rs` | Host API FFI 定义、事件类型常量 | `host_get_*`, `host_emit_event` |
| `src/exo_ghost_hunter.rs` | `GhostHunterDetector` 完整实现 | `process_frame`, `anomaly_energy` |
| `src/vendor_common.rs` | 共享数据结构 | `CircularBuffer`, `Ema`, `WelfordStats` |
| `Cargo.toml` | 构建设置 | `default-pipeline` 特性需禁用 |

### 4.3 关键代码片段

#### 4.3.1 子载波分组处理 (ghost_hunter.rs:54-71)

```rust
let n_sc = if n_subcarriers < 0 { 0 } else { n_subcarriers as usize };
let max_sc = if n_sc > 32 { 32 } else { n_sc };
if max_sc < 8 { return; }

// 读取 CSI 数据
for i in 0..max_sc {
    unsafe {
        phases[i] = host_get_phase(i as i32);
        amplitudes[i] = host_get_amplitude(i as i32);
        variances[i] = host_get_variance(i as i32);
    }
}
```

#### 4.3.2 检测器调用 (ghost_hunter.rs:76-87)

```rust
let detector = unsafe { &mut *core::ptr::addr_of_mut!(DETECTOR) };
let events = detector.process_frame(
    &phases[..max_sc],
    &amplitudes[..max_sc],
    &variances[..max_sc],
    presence,
    motion_energy,
);

for &(event_id, value) in events {
    emit(event_id, value);
}
```

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖

```toml
[dependencies]
libm = "0.2"  # no_std 数学函数
```

### 5.2 内部模块依赖

```rust
// 从 lib crate 导入
use wifi_densepose_wasm_edge::{
    host_get_phase, host_get_amplitude, host_get_variance,
    host_get_presence, host_get_motion_energy,
    host_emit_event, host_log,
    exo_ghost_hunter::GhostHunterDetector,
};
```

### 5.3 Host 环境依赖

| 依赖项 | 说明 |
|--------|------|
| WASM3 Runtime | ESP32-S3 上的 WASM 解释器 |
| CSI Firmware | 提供 CSI 数据的 ESP32 固件 |
| HTTP Upload API | `/api/wasm/upload` 用于模块上传 |
| Event System | 处理事件 ID 650-653 的上报 |

### 5.4 构建配置

```toml
[[bin]]
name = "ghost_hunter"
path = "src/bin/ghost_hunter.rs"
required-features = []  # 必须禁用 default-pipeline
```

构建命令：
```bash
cargo build --bin ghost_hunter --target wasm32-unknown-unknown --release
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 描述 | 缓解措施 |
|------|----------|------|----------|
| **静态可变状态** | 中 | `static mut DETECTOR` 使用 `unsafe` | 确保单线程 WASM 执行环境 |
| **数组越界** | 低 | 子载波索引检查已存在 | 保持 `max_sc < 32` 限制 |
| **除零风险** | 低 | `phase_var < 1e-10` 检查 | 已在 `check_periodicity` 中处理 |
| **事件缓冲区溢出** | 低 | 静态 `EVENTS[4]` 数组 | 最多 4 个事件，当前使用安全 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| `n_subcarriers < 8` | 直接返回，不处理 |
| `presence != 0` | 重置状态，不检测 |
| `empty_frames < 40` | 仅学习基线，不生成事件 |
| `phase_var < 1e-10` | 跳过周期性检测 |
| `anomaly_energy < 0.001` | 定时器不上报 |

### 6.3 性能特征

| 指标 | 值 | 说明 |
|------|-----|------|
| 预算等级 | S (Standard) | < 5ms 每帧 |
| 内存占用 | ~24 KB | 主要来自缓冲区 |
| 处理延迟 | < 5ms | 自相关计算 O(N*L) |
| 帧率支持 | 20 Hz | 设计目标 |

### 6.4 改进建议

#### 6.4.1 短期改进

1. **添加更多事件类型**：
   - 当前仅 4 个事件 ID，可扩展支持更多细分类别
   - 建议添加 `EVENT_ANOMALY_END` 标记异常结束

2. **优化自相关计算**：
   - 当前使用 O(N*L) 算法，可考虑 FFT 加速（但内存开销更大）
   - 对于 64 点数据，当前方法已足够高效

3. **添加配置参数**：
   - 当前所有常量为编译时固定
   - 建议通过 Host API 支持运行时配置阈值

#### 6.4.2 中期改进

1. **多区域支持**：
   - 当前仅支持单区域检测
   - 可扩展为支持多区域独立检测（如房间分区）

2. **机器学习集成**：
   - 当前基于规则分类
   - 可集成轻量级决策树或 SVM 提高分类准确率

3. **历史数据持久化**：
   - 当前所有状态在内存
   - 支持将基线保存到 Flash，跨重启恢复

#### 6.4.3 长期改进

1. **与其他模块联动**：
   - 与 `coherence` 模块联动，在信号质量差时暂停检测
   - 与 `occupancy` 模块联动，提供冗余存在检测

2. **自适应阈值**：
   - 当前固定 3σ 阈值
   - 可实现基于历史误报的 adaptive threshold

3. **可视化支持**：
   - 通过 Desktop UI 展示实时异常能量曲线
   - 显示历史异常事件时间线

### 6.5 测试覆盖

当前测试位于 `src/exo_ghost_hunter.rs` 的 `#[cfg(test)]` 模块：

| 测试用例 | 覆盖场景 |
|----------|----------|
| `test_const_new` | 初始化状态验证 |
| `test_presence_blocks_detection` | presence 非零时阻断检测 |
| `test_quiet_room_no_anomaly` | 安静房间不误报 |
| `test_high_variance_triggers_anomaly` | 高方差触发异常 |
| `test_anomaly_class_values` | 枚举值验证 |
| `test_insufficient_subcarriers` | 子载波不足处理 |
| `test_hidden_breathing_detection` | 隐藏呼吸检测 |
| `test_reset` | 状态重置功能 |

**建议补充测试**：
- 漂移检测场景测试
- 周期性异常检测测试
- 边界条件测试（空输入、极大值）
- 长时间运行稳定性测试

---

## 7. 相关文档与资源

### 7.1 代码文件

- `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/bin/ghost_hunter.rs` - 本文件
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/exo_ghost_hunter.rs` - 检测器实现
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/lib.rs` - Host API 定义
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/vendor_common.rs` - 共享工具

### 7.2 测试文件

- `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/tests/vendor_modules_test.rs` - 集成测试
- `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/tests/budget_compliance.rs` - 性能预算测试

### 7.3 UI 集成

- `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/ui/src/pages/EdgeModules.tsx` - Desktop UI 模块库

---

*文档生成时间: 2026-04-05*
*研究范围: 代码、配置、测试、脚本*
*排除范围: README、docs、Docs 等文档*
