# wifi-densepose-wasm-edge 研究文档

## 目录
1. [场景与职责](#场景与职责)
2. [功能点目的](#功能点目的)
3. [具体技术实现](#具体技术实现)
4. [关键代码路径与文件引用](#关键代码路径与文件引用)
5. [依赖与外部交互](#依赖与外部交互)
6. [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 1.1 项目定位

`wifi-densepose-wasm-edge` 是 WiFi-DensePose 项目的 **Tier 3 边缘计算模块**，遵循 ADR-040 架构规范。该 crate 将 sensing 算法编译为 WebAssembly (WASM) 格式，运行在 ESP32-S3 微控制器上的 WASM3 解释器中。

### 1.2 核心职责

| 职责 | 描述 |
|------|------|
| **边缘推理** | 在 ESP32-S3 上执行 CSI (Channel State Information) 数据处理 |
| **热加载** | 支持通过 HTTP API 动态上传/替换 WASM 模块 |
| **多场景感知** | 提供 50+ 感知算法模块，覆盖医疗、安全、建筑、零售、工业等领域 |
| **事件输出** | 通过标准化事件 ID 向主机报告检测结果 |
| **资源受限** | 在 128KB WASM 内存限制下运行，无堆分配 |

### 1.3 架构层级

```
┌─────────────────────────────────────────────────────────────┐
│ Tier 1: ESP32 Firmware (C/C++)                              │
│   - CSI 数据采集                                            │
│   - WiFi 协议栈                                             │
│   - HTTP API / WASM3 运行时                                 │
├─────────────────────────────────────────────────────────────┤
│ Tier 2: DSP Pipeline (Rust/C)                               │
│   - 信号预处理                                              │
│   - 基础特征提取                                            │
├─────────────────────────────────────────────────────────────┤
│ Tier 3: WASM Edge (本 crate) ←── 当前研究目标               │
│   - 高级感知算法                                            │
│   - 事件生成与上报                                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 功能点目的

### 2.1 模块分类体系 (ADR-041)

| 类别 | 事件 ID 范围 | 模块数量 | 典型应用场景 |
|------|-------------|---------|-------------|
| **Core (旗舰)** | 0-99 | 6 | 手势检测、一致性监控、异常检测 |
| **Medical** | 100-199 | 5 | 睡眠呼吸暂停、心律失常、癫痫检测 |
| **Security** | 200-299 | 5 | 周界入侵、武器检测、尾随检测 |
| **Smart Building** | 300-399 | 5 | HVAC 控制、照明分区、电梯计数 |
| **Retail** | 400-499 | 5 | 排队长度、热力图、客流分析 |
| **Industrial** | 500-599 | 5 | 叉车接近、密闭空间、结构振动 |
| **Exotic/Research** | 600-699 | 9 | 梦境阶段、情绪检测、植物生长 |
| **Signal Intelligence** | 700-729 | 6 | Flash Attention、稀疏恢复、最优传输 |
| **Adaptive Learning** | 730-759 | 4 | DTW 手势学习、异常吸引子、元适应 |
| **Spatial Reasoning** | 760-789 | 3 | PageRank 影响、微 HNSW、脉冲跟踪 |
| **Temporal Analysis** | 790-819 | 3 | 模式序列、时序逻辑守卫、GOAP |
| **AI Security** | 820-849 | 2 | 提示盾、行为画像 |
| **Quantum-Inspired** | 850-879 | 2 | 量子一致性、干涉搜索 |
| **Autonomous Systems** | 880-899 | 2 | 心理符号推理、自愈网格 |

### 2.2 核心功能模块

#### 2.2.1 Gesture Detection (`gesture.rs`)
- **目的**: 基于 DTW (Dynamic Time Warping) 的手势识别
- **模板**: 预定义 4 种手势 (Wave, Push, Pull, Swipe)
- **技术**: Sakoe-Chiba 带约束的 DTW，降低计算复杂度

#### 2.2.2 Coherence Monitor (`coherence.rs`)
- **目的**: 评估信号相干性，检测多径干扰
- **算法**: 相位相量 (phasor) 平均一致性
- **输出**: Accept/Warn/Reject 三门限状态

#### 2.2.3 Anomaly Detector (`adversarial.rs`)
- **目的**: 检测物理上不可能的 CSI 信号
- **检测项**: 相位跳变、幅度平坦、能量尖峰
- **应用**: 防重放攻击、传感器故障检测

#### 2.2.4 RVF Container (`rvf.rs`)
- **目的**: WASM 模块打包格式
- **结构**: Header(32B) + Manifest(96B) + WASM + Signature(64B)
- **安全**: SHA-256 构建哈希 + Ed25519 签名

---

## 具体技术实现

### 3.1 Host API (主机接口)

WASM 模块通过 `#[link(wasm_import_module = "csi")]` 导入 ESP32 固件提供的函数：

```rust
// 文件: src/lib.rs (lines 146-184)
#[cfg(target_arch = "wasm32")]
#[link(wasm_import_module = "csi")]
extern "C" {
    #[link_name = "csi_get_phase"]
    pub fn host_get_phase(subcarrier: i32) -> f32;
    
    #[link_name = "csi_get_amplitude"]
    pub fn host_get_amplitude(subcarrier: i32) -> f32;
    
    #[link_name = "csi_get_variance"]
    pub fn host_get_variance(subcarrier: i32) -> f32;
    
    #[link_name = "csi_get_bpm_breathing"]
    pub fn host_get_bpm_breathing() -> f32;
    
    #[link_name = "csi_get_bpm_heartrate"]
    pub fn host_get_bpm_heartrate() -> f32;
    
    #[link_name = "csi_get_presence"]
    pub fn host_get_presence() -> i32;
    
    #[link_name = "csi_get_motion_energy"]
    pub fn host_get_motion_energy() -> f32;
    
    #[link_name = "csi_get_n_persons"]
    pub fn host_get_n_persons() -> i32;
    
    #[link_name = "csi_get_timestamp"]
    pub fn host_get_timestamp() -> i32;
    
    #[link_name = "csi_emit_event"]
    pub fn host_emit_event(event_type: i32, value: f32);
    
    #[link_name = "csi_log"]
    pub fn host_log(ptr: i32, len: i32);
    
    #[link_name = "csi_get_phase_history"]
    pub fn host_get_phase_history(buf_ptr: i32, max_len: i32) -> i32;
}
```

### 3.2 模块生命周期

```rust
// 文件: src/lib.rs (lines 608-662)

// 模块加载时调用 (一次性)
#[no_mangle]
pub extern "C" fn on_init() { ... }

// 每 CSI 帧调用 (~20 Hz)
#[no_mangle]
pub extern "C" fn on_frame(n_subcarriers: i32) { ... }

// 定时器回调 (默认 1 秒间隔)
#[no_mangle]
pub extern "C" fn on_timer() { ... }
```

### 3.3 关键数据结构

#### 3.3.1 DTW 距离计算 (gesture.rs)

```rust
// 文件: src/gesture.rs (lines 186-235)
fn dtw_distance(a: &[f32], b: &[f32]) -> f32 {
    const MAX_N: usize = MAX_WINDOW_LEN;   // 60
    const MAX_M: usize = MAX_TEMPLATE_LEN; // 40
    let mut cost = [[f32::MAX; MAX_M]; MAX_N]; // 栈上分配 2400 个 f32
    
    // Sakoe-Chiba 带约束
    let diff = if i > j { i - j } else { j - i };
    if diff > BAND_WIDTH { continue; }
    
    cost[n - 1][m - 1] / path_len  // 归一化
}
```

#### 3.3.2 相量相干性 (coherence.rs)

```rust
// 文件: src/coherence.rs (lines 86-108)
let delta = phases[i] - self.prev_phases[i];
sum_re += cosf(delta);  // 相量实部
sum_im += sinf(delta);  // 相量虚部

let mean_re = sum_re / n;
let mean_im = sum_im / n;
let coherence = sqrtf(mean_re * mean_re + mean_im * mean_im); // [0, 1]
```

#### 3.3.3 Flash Attention (sig_flash_attention.rs)

```rust
// 文件: src/sig_flash_attention.rs (lines 76-91)
// Q = current phase, K = previous phase, V = amplitude
let scale = sqrtf(N_GROUPS as f32);
for g in 0..N_GROUPS { 
    scores[g] = q[g] * self.prev_group_phases[g] / scale; 
}

// 数值稳定的 softmax
let mut max_s = scores[0];
for g in 1..N_GROUPS { if scores[g] > max_s { max_s = scores[g]; } }
for g in 0..N_GROUPS {
    exp_s[g] = expf(scores[g] - max_s);
    exp_sum += exp_s[g];
}
```

### 3.4 事件系统

事件 ID 采用分层编码 (src/lib.rs, lines 206-549)：

```rust
pub mod event_types {
    // Core
    pub const GESTURE_DETECTED: i32 = 1;
    pub const COHERENCE_SCORE: i32 = 2;
    pub const ANOMALY_DETECTED: i32 = 3;
    
    // Medical (100-199)
    pub const VITAL_TREND: i32 = 100;
    pub const BRADYPNEA: i32 = 101;
    pub const APNEA: i32 = 105;
    
    // Security (200-299)
    pub const INTRUSION_ALERT: i32 = 200;
    pub const PERIMETER_BREACH: i32 = 210;
    
    // ... 更多类别
}
```

### 3.5 共享工具库 (vendor_common.rs)

| 类型 | 用途 | 关键方法 |
|------|------|---------|
| `CircularBuffer<const N: usize>` | 固定大小循环缓冲区 | `push()`, `get()`, `latest()` |
| `Ema` | 指数移动平均 | `update()`, `reset()` |
| `WelfordStats` | 在线均值/方差计算 | `update()`, `mean()`, `variance()` |
| `FixedPriorityQueue<const CAP: usize>` | 固定容量优先队列 | `insert()`, `peek_max()` |
| `dtw_distance()` | 动态时间规整 | 支持 Sakoe-Chiba 带约束 |

---

## 关键代码路径与文件引用

### 4.1 目录结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── Cargo.toml                    # 包配置
├── Cargo.lock                    # 依赖锁定
├── .cargo/
│   └── config.toml              # WASM 构建配置
├── .claude-flow/
│   └── .trend-cache.json        # 趋势缓存 (研究目标)
├── src/
│   ├── lib.rs                   # 库入口 + Host API
│   ├── gesture.rs               # DTW 手势检测
│   ├── coherence.rs             # 相量相干性
│   ├── adversarial.rs           # 异常/攻击检测
│   ├── rvf.rs                   # RVF 容器格式
│   ├── occupancy.rs             #  occupancy 分区
│   ├── vital_trend.rs           # 生命体征趋势
│   ├── intrusion.rs             # 入侵检测
│   ├── vendor_common.rs         # 共享工具库
│   │
│   ├── med_*.rs                 # 医疗模块 (5个)
│   ├── sec_*.rs                 # 安全模块 (5个)
│   ├── bld_*.rs                 # 建筑模块 (5个)
│   ├── ret_*.rs                 # 零售模块 (5个)
│   ├── ind_*.rs                 # 工业模块 (5个)
│   ├── exo_*.rs                 # 研究模块 (9个)
│   ├── sig_*.rs                 # 信号智能 (6个)
│   ├── lrn_*.rs                 # 自适应学习 (4个)
│   ├── spt_*.rs                 # 空间推理 (3个)
│   ├── tmp_*.rs                 # 时序分析 (3个)
│   ├── ais_*.rs                 # AI 安全 (2个)
│   ├── qnt_*.rs                 # 量子启发 (2个)
│   └── aut_*.rs                 # 自主系统 (2个)
│
│   └── bin/
│       └── ghost_hunter.rs      # 独立可执行示例
│
└── tests/
    ├── budget_compliance.rs     # 24模块性能预算测试
    ├── vendor_modules_test.rs   # 集成测试 (72+ tests)
    └── vendor_modules_bench.rs  # 基准测试
```

### 4.2 关键文件详解

#### lib.rs (662 行)
- **模块声明**: 50+ 模块的 pub mod 声明
- **Host FFI**: 11 个外部函数导入
- **事件注册表**: 206-549 行的完整事件 ID 定义
- **默认流水线**: CombinedState 组合 gesture + coherence + adversarial

#### gesture.rs (335 行)
- **GestureDetector**: 主检测器结构体
- **DTW 模板**: 4 个预定义手势模板 (Wave, Push, Pull, Swipe)
- **Sakoe-Chiba**: BAND_WIDTH=5 的约束 DTW
- **冷却机制**: 40 帧冷却避免重复检测

#### coherence.rs (254 行)
- **CoherenceMonitor**: 相干性监控器
- **三门限状态机**: Accept (>=0.7) / Warn (0.4-0.7) / Reject (<0.4)
- **EMA 平滑**: ALPHA=0.1 的指数平滑

#### adversarial.rs (307 行)
- **AnomalyDetector**: 异常检测器
- **四项检查**: 相位跳变、幅度平坦、能量尖峰、一致性检查
- **基线校准**: 100 帧基线积累期

#### vendor_common.rs (642 行)
- **CircularBuffer**: const 泛型循环缓冲区
- **Ema**: 指数移动平均
- **WelfordStats**: O(1) 内存在线统计
- **FixedPriorityQueue**: 固定容量最大堆
- **DTW 工具函数**: 支持带约束版本

### 4.3 测试覆盖

| 测试文件 | 测试数量 | 覆盖内容 |
|---------|---------|---------|
| `vendor_modules_test.rs` | 72+ | 24 个 vendor 模块的功能测试 |
| `budget_compliance.rs` | 25 | 性能预算合规测试 (L<2ms, S<5ms, H<10ms) |
| `vendor_modules_bench.rs` | 1 | 1000 次迭代的基准测试 |

---

## 依赖与外部交互

### 5.1 Cargo 依赖

```toml
# Cargo.toml (lines 15-19)
[dependencies]
libm = "0.2"           # no_std 数学库
sha2 = { version = "0.10", optional = true, default-features = false }
```

### 5.2 特性标志

| 特性 | 描述 |
|------|------|
| `default` | 启用 `default-pipeline` |
| `std` | 启用标准库支持 (用于主机测试和 RVF builder) |
| `default-pipeline` | 包含组合流水线入口点 |

### 5.3 构建配置

```toml
# .cargo/config.toml
[target.wasm32-unknown-unknown]
rustflags = [
  "-C", "link-arg=-z",
  "-C", "link-arg=stack-size=8192",      # 8KB 栈
  "-C", "link-arg=--initial-memory=131072", # 128KB 初始内存
  "-C", "link-arg=--max-memory=131072",     # 128KB 最大内存
  # 禁用高级 WASM 特性以兼容 ESP32
  "-C", "target-feature=-bulk-memory,-nontrapping-fptoint,-sign-ext,-reference-types,-multivalue,-mutable-globals",
]
```

### 5.4 主机交互协议

```
┌─────────────┐     CSI Data      ┌─────────────┐
│ ESP32       │ ─────────────────>│ WASM Module │
│ Firmware    │  (phase/amp/var)  │  (Tier 3)   │
│ (Tier 1+2)  │                   │             │
│             │<───────────────── │             │
│             │   Events (i32,    │             │
│             │    f32) pairs     │             │
└─────────────┘                   └─────────────┘
```

### 5.5 RVF 部署流程

```
1. cargo build --target wasm32-unknown-unknown --release
   ↓
2. 生成 .wasm 文件
   ↓
3. RVF builder (std feature) 打包
   ↓
4. POST /api/wasm/upload → ESP32
   ↓
5. WASM3 运行时加载执行
```

---

## 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存安全
| 风险 | 位置 | 缓解措施 |
|------|------|---------|
| 栈溢出 | DTW 成本矩阵 (2400 f32) | 固定大小数组，编译期检查 |
| 除零 | 相干性计算 | H-01 fix: n_sc==0 检查 |
| 负数转 usize | on_frame 参数 | M-01 fix: 负数处理为 0 |
| 静态可变状态 | EVENTS 数组 | unsafe 块限制在最小范围 |

#### 6.1.2 数值稳定性
- **DTW 归一化**: 使用路径长度归一化避免序列长度偏差
- **Softmax 稳定**: 减去最大值后再 exp
- **除零保护**: 基线值小于阈值时使用默认值

### 6.2 边界限制

| 参数 | 限制值 | 说明 |
|------|-------|------|
| WASM 内存 | 128 KB | 由 ESP32 硬件决定 |
| 子载波数 | 最大 32 | CSI 数据维度 |
| 帧率 | ~20 Hz | 受 WiFi 信标间隔限制 |
| DTW 模板长度 | 40 | 最大手势模板长度 |
| 观察窗口 | 60 | 最大滑动窗口长度 |
| 事件缓冲区 | 4-12 | 每帧最大事件数 |

### 6.3 改进建议

#### 6.3.1 性能优化
1. **SIMD 支持**: 探索 WASM SIMD 128 在 ESP32-S3 上的可行性
2. **增量 DTW**: 实现增量式 DTW 避免重复计算
3. **稀疏矩阵**: 对于稀疏恢复模块使用压缩存储

#### 6.3.2 功能扩展
1. **模型热更新**: 支持运行时更新 ML 模型参数
2. **多模块组合**: 允许动态组合多个 WASM 模块
3. **联邦学习**: 在边缘设备上执行模型微调

#### 6.3.3 安全加固
1. **内存沙箱**: 使用 Wasmtime 替代 WASM3 获得更强隔离
2. **签名验证**: RVF 签名验证在 ESP32 端实现
3. **资源限制**: 添加执行时间限制和燃料计量

#### 6.3.4 测试增强
1. **模糊测试**: 对 CSI 输入进行模糊测试
2. **硬件在环**: 使用真实 ESP32 进行 CI 测试
3. **功耗测试**: 验证各模块的功耗预算

### 6.4 技术债务

| 问题 | 位置 | 建议修复 |
|------|------|---------|
| 静态可变状态 | 多处 EVENTS 数组 | 考虑使用 Cell/RefCell 或重新设计 API |
| unsafe 块过多 | vendor_common.rs | 封装安全抽象层 |
| 重复代码 | 24 个 vendor 模块 | 提取更多通用宏/模板 |
| 硬编码阈值 | 各检测器 | 支持运行时配置 |

---

## 附录

### A. 事件 ID 速查表

```
0-99:    Core (gesture, coherence, anomaly)
100-199: Medical (vital trends, apnea, cardiac)
200-299: Security (intrusion, perimeter, weapons)
300-399: Smart Building (occupancy, HVAC, lighting)
400-499: Retail (traffic, dwell time, queues)
500-599: Industrial (vibration, proximity, livestock)
600-699: Exotic (dream, emotion, plant growth)
700-729: Signal Intelligence
730-759: Adaptive Learning
760-789: Spatial Reasoning
790-819: Temporal Analysis
820-849: AI Security
850-879: Quantum-Inspired
880-899: Autonomous Systems
```

### B. 性能预算等级

| 等级 | 预算 | 模块示例 |
|------|------|---------|
| L (Lightweight) | < 2ms | sig_coherence_gate, lrn_ewc_lifelong |
| S (Standard) | < 5ms | sig_flash_attention, ais_prompt_shield |
| H (Heavy) | < 10ms | sig_sparse_recovery, qnt_quantum_coherence |

### C. 构建命令

```bash
# 开发构建
cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown

# 发布构建 (优化大小)
cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown --release

# 运行测试 (需要 std feature)
cargo test -p wifi-densepose-wasm-edge --features std

# 预算合规测试
cargo test -p wifi-densepose-wasm-edge --features std --test budget_compliance -- --nocapture

# 独立模块构建示例
cargo build --bin ghost_hunter --target wasm32-unknown-unknown --release
```

---

*研究执行器: kimi | 模型: k2p5*
*研究时间: 2026-04-05*
