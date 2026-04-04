# WiFi-DensePose WASM Edge - `src/bin` 目录研究文档

**研究目标**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/src/bin`  
**研究范围**: 代码、配置、测试及实现上下文  
**执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 目录定位

`src/bin/` 目录是 `wifi-densepose-wasm-edge` crate 的**独立二进制目标**存放位置。该 crate 是 WiFi-DensePose 项目的 Rust 移植版本中的 WASM 边缘计算模块，专门用于 ESP32-S3 设备的 Tier 3 热加载模块系统（ADR-040）。

### 1.2 核心职责

该目录目前包含单个二进制目标 `ghost_hunter`，其职责包括：

1. **独立 WASM 模块编译**: 生成自包含的 `.wasm` 二进制文件，可作为热加载模块部署到 ESP32-S3
2. **异常检测功能**: 实现 "Ghost Hunter" 环境异常检测器，在房间报告为空时监测 CSI（Channel State Information）数据中的异常扰动
3. **边缘计算卸载**: 将特定感知算法从主机固件卸载到 WASM 运行时，实现灵活的功能扩展

### 1.3 架构层级

```
┌─────────────────────────────────────────────────────────────┐
│                    ESP32-S3 主机固件                         │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              WASM3 解释器 (Tier 3)                     │  │
│  │  ┌───────────────────────────────────────────────┐   │  │
│  │  │   ghost_hunter.wasm (本目录产物)               │   │  │
│  │  │   - on_init()                                  │   │  │
│  │  │   - on_frame(n_subcarriers)  ← ~20Hz          │   │  │
│  │  │   - on_timer()                                 │   │  │
│  │  └───────────────────────────────────────────────┘   │  │
│  └───────────────────────────────────────────────────────┘  │
│                      ↑ Host API (FFI)                       │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Tier 2 DSP 处理层                         │  │
│  │   - 相位/幅度/方差计算                                 │  │
│  │   - 存在检测、运动能量估计                              │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 Ghost Hunter 检测器功能

`ghost_hunter.rs` 实现的环境异常检测器具有以下功能目标：

| 功能 | 目的 | 事件ID |
|------|------|--------|
| **异常检测** | 在空房间状态下检测 CSI 数据中的异常能量 | 650 |
| **异常分类** | 将异常分类为脉冲型、周期型、漂移型、随机型 | 651 |
| **隐藏存在检测** | 检测隐藏的呼吸特征（0.15-0.5Hz 相位振荡） | 652 |
| **环境漂移监测** | 监测慢速单调相位/幅度基线漂移 | 653 |

### 2.2 异常分类定义

```rust
pub enum AnomalyClass {
    None = 0,       // 无异常
    Impulsive = 1,  // 脉冲型: <5帧的短时瞬态（物体掉落、热胀冷缩）
    Periodic = 2,   // 周期型: 可检测周期性的重复扰动（HVAC、隐藏呼吸）
    Drift = 3,      // 漂移型: 慢速单调漂移（温度变化、湿度变化、气体泄漏）
    Random = 4,     // 随机型: 无规律随机扰动（电磁干扰、Wi-Fi 信道干扰）
}
```

### 2.3 部署流程

1. **编译**: `cargo build --bin ghost_hunter --target wasm32-unknown-unknown --release`
2. **上传**: POST 到 `http://<esp32-ip>/api/wasm/upload`
3. **加载**: ESP32 主机通过 WASM3 解释器加载模块
4. **运行**: 主机调用 `on_init()` → 周期性调用 `on_frame()` / `on_timer()`

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 WASM 生命周期钩子

```rust
// 模块加载时调用（一次性）
#[no_mangle]
pub extern "C" fn on_init() {
    log_str("ghost-hunter v1.0: anomaly detector active");
}

// 每 CSI 帧调用（~20Hz）
#[no_mangle]
pub extern "C" fn on_frame(n_subcarriers: i32) {
    // 1. 从 Host API 读取 CSI 数据
    // 2. 调用 GhostHunterDetector::process_frame()
    // 3. 通过 host_emit_event() 输出事件
}

// 定时器回调（默认定时 1 秒）
#[no_mangle]
pub extern "C" fn on_timer() {
    // 输出异常能量汇总
}
```

#### 3.1.2 数据处理流程

```
CSI Frame (n_subcarriers)
    ↓
Host API 读取
    ├─ host_get_phase(i)      → phases[32]
    ├─ host_get_amplitude(i)  → amplitudes[32]
    ├─ host_get_variance(i)   → variances[32]
    ├─ host_get_presence()    → presence (0=空房间)
    └─ host_get_motion_energy() → motion_energy
    ↓
GhostHunterDetector::process_frame()
    ├─ 子载波分组聚合 (8组)
    ├─ 噪声基底更新 (EWMA, α=0.001)
    ├─ 异常能量计算 (阈值 = 3σ)
    ├─ 周期性检测 (自相关, 最大滞后16)
    ├─ 漂移检测 (同号连续帧计数)
    ├─ 隐藏呼吸检测 (5-15滞后自相关)
    ↓
事件输出 (host_emit_event)
```

### 3.2 关键数据结构

#### 3.2.1 GhostHunterDetector 结构

```rust
pub struct GhostHunterDetector {
    // 噪声基底估计（每子载波组一个 EMA）
    noise_floor: [Ema; N_GROUPS],           // 8组，α=0.001
    
    // 异常能量缓冲区（用于历史分析）
    anomaly_buf: [CircularBuffer<64>; 8],   // 64点 = 3.2秒@20Hz
    
    // 相位历史（用于周期性检测）
    phase_buf: CircularBuffer<64>,
    
    // 自相关计算缓冲区
    autocorr: [f32; MAX_LAG],               // 16个滞后
    
    // 漂移检测状态
    drift_frames: u32,                      // 同号连续帧计数
    drift_sign_positive: bool,
    prev_agg_amp: f32,
    
    // 异常能量平滑
    anomaly_energy_ema: Ema,                // α=0.1
    
    // 当前状态
    current_class: AnomalyClass,
    hidden_presence_score: f32,
    empty_frames: u32,                      // 空房间帧计数
    frame_count: u32,
    
    // 统计计算
    phase_stats: WelfordStats,              // 在线均值/方差
}
```

#### 3.2.2 共享工具结构（vendor_common.rs）

```rust
// 固定大小循环缓冲区（无堆分配）
pub struct CircularBuffer<const N: usize> {
    buf: [f32; N],
    head: usize,    // 写入位置
    len: usize,     // 当前元素数
}

// 指数移动平均
pub struct Ema {
    value: f32,         // 当前平滑值
    alpha: f32,         // 平滑因子
    initialized: bool,
}

// Welford 在线统计（单遍计算均值/方差）
pub struct WelfordStats {
    count: u32,
    mean: f32,
    m2: f32,            // 方差计算中间值
}
```

### 3.3 核心算法实现

#### 3.3.1 异常检测算法

```rust
// 噪声基底更新（慢速 EWMA）
self.noise_floor[g].update(group_var[g]);
let floor = self.noise_floor[g].value;

// 异常能量 = 超过 3σ 阈值的部分
let excess = if group_var[g] > floor * ANOMALY_SIGMA {
    group_var[g] - floor
} else {
    0.0
};
```

#### 3.3.2 周期性检测（自相关）

```rust
fn check_periodicity(&mut self) -> bool {
    let phase_mean = self.phase_stats.mean();
    let phase_var = self.phase_stats.variance();
    let inv_var = 1.0 / phase_var;
    
    // 计算滞后 1..MAX_LAG 的自相关
    for k in 0..MAX_LAG {
        let lag = k + 1;
        let pairs = fill - lag;
        let mut sum = 0.0f32;
        for t in 0..pairs {
            let a = self.phase_buf.get(t) - phase_mean;
            let b = self.phase_buf.get(t + lag) - phase_mean;
            sum += a * b;
        }
        self.autocorr[k] = (sum / pairs as f32) * inv_var;
    }
    
    // 检测峰值（>0.4 阈值）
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

#### 3.3.3 隐藏呼吸检测

```rust
// 在特定滞后范围（5-15）检测呼吸频率
// 对应 20Hz 采样率下的 1.33-4Hz（80-240 BPM，覆盖呼吸和心率）
const BREATHING_LAG_MIN: usize = 5;   // 4Hz @ 20Hz
const BREATHING_LAG_MAX: usize = 15;  // 1.33Hz @ 20Hz
```

### 3.4 Host API 协议

#### 3.4.1 FFI 导入函数（"csi" 命名空间）

```rust
#[link(wasm_import_module = "csi")]
extern "C" {
    // 数据获取
    pub fn host_get_phase(subcarrier: i32) -> f32;
    pub fn host_get_amplitude(subcarrier: i32) -> f32;
    pub fn host_get_variance(subcarrier: i32) -> f32;
    pub fn host_get_presence() -> i32;           // 0=空，>0=有人
    pub fn host_get_motion_energy() -> f32;
    
    // 输出
    pub fn host_emit_event(event_type: i32, value: f32);
    pub fn host_log(ptr: i32, len: i32);         // 调试日志
}
```

#### 3.4.2 事件类型注册（ADR-041）

```rust
// 650 系列: Exotic / Research
pub const EXO_ANOMALY_DETECTED: i32 = 650;   // 异常能量 [0,1]
pub const EXO_ANOMALY_CLASS: i32 = 651;      // 分类 (1-4)
pub const HIDDEN_PRESENCE: i32 = 652;        // 隐藏存在置信度
pub const ENVIRONMENTAL_DRIFT: i32 = 653;    // 漂移幅度
```

---

## 4. 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── Cargo.toml                    # crate 配置
├── Cargo.lock                    # 依赖锁定
├── .cargo/
│   └── config.toml              # WASM 构建配置
├── src/
│   ├── lib.rs                   # 库入口，Host API FFI，默认流水线
│   ├── bin/
│   │   └── ghost_hunter.rs      # 【本研究目标】独立二进制
│   ├── exo_ghost_hunter.rs      # GhostHunterDetector 实现
│   ├── vendor_common.rs         # 共享工具（CircularBuffer, Ema, WelfordStats）
│   └── ...                      # 其他 60+ 个模块
└── tests/
    ├── budget_compliance.rs     # 性能预算测试（24模块）
    └── vendor_modules_test.rs   # 功能测试（72+测试）
```

### 4.2 关键代码路径

| 路径 | 功能 | 行数 |
|------|------|------|
| `src/bin/ghost_hunter.rs` | WASM 二进制入口，生命周期钩子 | 108 |
| `src/exo_ghost_hunter.rs` | 核心检测算法实现 | 610 |
| `src/vendor_common.rs` | 共享数据结构和工具函数 | 642 |
| `src/lib.rs` | Host API FFI 绑定，事件类型定义 | 662 |
| `tests/budget_compliance.rs` | 性能预算合规测试 | 653 |
| `tests/vendor_modules_test.rs` | 功能集成测试 | 1179 |

### 4.3 关键代码片段

#### 4.3.1 子载波分组聚合

```rust
// src/exo_ghost_hunter.rs:228-253
let subs_per = n_sc / N_GROUPS;  // 32/8 = 4 子载波/组
for g in 0..N_GROUPS {
    let start = g * subs_per;
    let end = if g == N_GROUPS - 1 { n_sc } else { start + subs_per };
    // 计算每组平均幅度、方差、相位
    group_amp[g] = sa / count;
    group_var[g] = sv / count;
    group_phase[g] = sp / count;
}
```

#### 4.3.2 事件返回机制

```rust
// src/exo_ghost_hunter.rs:206-367
static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
// ... 填充事件 ...
unsafe { &EVENTS[..n_ev] }  // 返回事件切片
```

#### 4.3.3 WASM 条件编译

```rust
// src/bin/ghost_hunter.rs:12-13
#![cfg_attr(target_arch = "wasm32", no_std)]
#![cfg_attr(target_arch = "wasm32", no_main)]

// src/bin/ghost_hunter.rs:103-108
#[cfg(not(target_arch = "wasm32"))]
fn main() {
    // 非 WASM 目标时的占位 main
}
```

---

## 5. 依赖与外部交互

### 5.1 依赖项

```toml
[dependencies]
# 无 std 数学库（WASM 无 std 环境）
libm = "0.2"

# SHA-256 用于 RVF 构建哈希（可选）
sha2 = { version = "0.10", optional = true, default-features = false }
```

### 5.2 构建配置

```toml
# .cargo/config.toml
[target.wasm32-unknown-unknown]
rustflags = [
  "-C", "link-arg=-z",
  "-C", "link-arg=stack-size=8192",        # 8KB 栈
  "-C", "link-arg=--initial-memory=131072", # 128KB 初始内存
  "-C", "link-arg=--max-memory=131072",     # 128KB 最大内存
  # 禁用 WASM 特性以保证兼容性
  "-C", "target-feature=-bulk-memory,-nontrapping-fptoint,-sign-ext,-reference-types,-multivalue,-mutable-globals",
]
```

### 5.3 发布配置

```toml
[profile.release]
opt-level = "s"        # 优化大小
lto = true             # 链接时优化
codegen-units = 1      # 单代码生成单元
panic = "abort"        #  panic 时中止
strip = true           # 剥离符号
```

### 5.4 外部交互

| 交互方 | 接口类型 | 说明 |
|--------|----------|------|
| ESP32 主机固件 | Host API (FFI) | 导入 CSI 数据，导出事件 |
| WASM3 解释器 | WASM 运行时 | 模块加载和执行 |
| HTTP API | 部署接口 | `/api/wasm/upload` 端点 |
| libm | 库依赖 | 无 std 数学函数 |

---

## 6. 风险、边界与改进建议

### 6.1 风险分析

#### 6.1.1 内存安全风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| `static mut DETECTOR` | 中 | 全局可变状态，WASM 单线程但仍有 unsafe |
| `static mut EVENTS` | 中 | 模块级静态可变事件缓冲区 |
| `unsafe { host_log(...) }` | 低 | FFI 调用，依赖主机实现正确性 |

**缓解措施**:
- WASM 环境为单线程，无并发访问风险
- 使用 `core::ptr::addr_of_mut!` 获取指针避免未定义行为

#### 6.1.2 数值稳定性风险

```rust
// phase_stats.variance() 可能接近 0
let inv_var = 1.0 / phase_var;  // 可能除零

// 实际代码有保护
if phase_var < 1e-10 {
    return false;  // 或 0.0
}
```

#### 6.1.3 检测边界条件

| 边界条件 | 行为 |
|----------|------|
| `n_subcarriers < 8` | 提前返回，不处理 |
| `presence != 0` | 重置计数器，不检测 |
| `empty_frames < MIN_EMPTY_FRAMES` (40) | 仅更新噪声基底，不触发检测 |
| 子载波数量不匹配 | 取最小长度处理 |

### 6.2 性能边界

| 指标 | 值 | 说明 |
|------|-----|------|
| 处理预算 | <5ms (S级) | ADR-041 标准 |
| 内存限制 | 128KB | WASM 线性内存 |
| 栈限制 | 8KB | 链接器配置 |
| 子载波上限 | 32 | 硬编码数组大小 |
| 帧率 | ~20Hz | CSI 采样率 |

### 6.3 改进建议

#### 6.3.1 代码质量改进

1. **消除 `static mut`**:
   ```rust
   // 当前
   static mut DETECTOR: GhostHunterDetector = GhostHunterDetector::new();
   
   // 建议: 使用 UnsafeCell 或 once_cell
   use core::cell::UnsafeCell;
   static DETECTOR: UnsafeCell<GhostHunterDetector> = 
       UnsafeCell::new(GhostHunterDetector::new());
   ```

2. **事件缓冲区动态化**:
   ```rust
   // 当前: 固定大小 4
   static mut EVENTS: [(i32, f32); 4] = [(0, 0.0); 4];
   
   // 建议: 使用 SmallVec 或 const generic
   ```

3. **错误处理增强**:
   - 当前 `host_get_xxx` 返回原始值，无错误码
   - 建议添加 NaN/Infinity 检查

#### 6.3.2 算法改进

1. **自适应阈值**:
   ```rust
   // 当前: 固定 3σ 阈值
   const ANOMALY_SIGMA: f32 = 3.0;
   
   // 建议: 根据历史虚警率自适应调整
   ```

2. **多假设跟踪**:
   - 当前分类为互斥类别
   - 建议同时维护多个假设的概率

3. **频域分析**:
   - 当前使用时域自相关
   - 建议添加 FFT 进行频域呼吸检测

#### 6.3.3 测试覆盖

| 测试类型 | 当前状态 | 建议 |
|----------|----------|------|
| 单元测试 | 存在（模块内） | 增加边界条件测试 |
| 集成测试 | 存在（tests/） | 增加 WASM 运行时测试 |
| 性能测试 | 存在（budget_compliance.rs） | 增加内存使用测试 |
| 模糊测试 | 缺失 | 添加 CSI 数据模糊测试 |

#### 6.3.4 部署优化

1. **WASM 体积优化**:
   ```toml
   # 已启用，可进一步使用 wee_alloc
   [dependencies]
   wee_alloc = { version = "0.4", optional = true }
   ```

2. **增量上传**:
   - 当前: 完整 WASM 文件上传
   - 建议: 支持差分更新

3. **版本协商**:
   - 当前: 硬编码版本字符串
   - 建议: 添加 API 版本协商机制

---

## 7. 附录

### 7.1 事件 ID 注册表（相关部分）

```
0-99:    Core (gesture, coherence, anomaly)
100-199: Medical (vital trends, apnea)
200-299: Security (intrusion, perimeter)
300-399: Smart Building (occupancy, HVAC)
400-499: Retail (foot traffic)
500-599: Industrial (vibration)
600-699: Exotic / Research  ← Ghost Hunter 在此
    650: ANOMALY_DETECTED
    651: ANOMALY_CLASS
    652: HIDDEN_PRESENCE
    653: ENVIRONMENTAL_DRIFT
700-729: Signal Intelligence
730-759: Adaptive Learning
760-789: Spatial Reasoning
790-819: Temporal Analysis
820-849: AI Security
850-879: Quantum-Inspired
880-899: Autonomous Systems
```

### 7.2 构建命令参考

```bash
# 构建 ghost_hunter 二进制
cargo build --bin ghost_hunter --target wasm32-unknown-unknown --release

# 运行测试（需 std 特性）
cargo test -p wifi-densepose-wasm-edge --features std -- --nocapture

# 运行性能预算测试
cargo test -p wifi-densepose-wasm-edge --features std --test budget_compliance -- --nocapture

# 检查 WASM 大小
ls -la target/wasm32-unknown-unknown/release/ghost_hunter.wasm
wasm2wat target/wasm32-unknown-unknown/release/ghost_hunter.wasm | head -50
```

### 7.3 相关 ADR

- **ADR-040**: Tier 3 WASM Edge 架构
- **ADR-041**: 供应商集成模块规范（24模块，事件ID分配）

---

**文档结束**
