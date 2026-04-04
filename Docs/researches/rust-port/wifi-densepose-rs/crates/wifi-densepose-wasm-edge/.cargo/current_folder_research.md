# WiFi-DensePose WASM Edge .cargo 配置研究文档

## 研究对象

**目标路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/.cargo/config.toml`

**研究范围**: 
- `.cargo/config.toml` 配置文件本身
- 所在 crate 的代码结构 (`wifi-densepose-wasm-edge`)
- 调用方：ESP32 固件、WASM3 运行时
- 被调用方：CSI 数据处理模块、WASM 模块生命周期
- 测试与基准代码

---

## 1. 场景与职责

### 1.1 项目背景

`wifi-densepose-wasm-edge` 是 WiFi-DensePose 项目的 **Tier 3 边缘计算层**（遵循 ADR-040 架构决策）。该 crate 负责将感知算法编译为 WebAssembly (WASM) 模块，以便在 ESP32-S3 微控制器上通过 WASM3 解释器热加载执行。

**架构层级**:
- Tier 1: 原始 CSI 数据采集（ESP32 固件 C 代码）
- Tier 2: DSP 预处理（C/Rust 混合）
- **Tier 3: WASM 边缘算法（本 crate）**

### 1.2 .cargo/config.toml 的核心职责

该配置文件是 **WASM 编译的关键配置**，定义了 `wasm32-unknown-unknown` 目标的链接参数和编译标志：

| 职责 | 说明 |
|------|------|
| **栈大小控制** | 设置 WASM 模块的栈空间为 8KB (`stack-size=8192`) |
| **内存限制** | 固定初始内存和最大内存为 128KB (`131072` bytes) |
| **特性禁用** | 禁用 WASM 高级特性以确保 ESP32 兼容性 |
| **目标平台** | 明确指定 `wasm32-unknown-unknown` 目标 |

### 1.3 为什么需要这些配置

ESP32-S3 资源极其受限：
- **RAM**: 通常 512KB 可用
- **CPU**: 双核 Xtensa LX7 @ 240MHz
- **WASM3 解释器**: 需要极简的 WASM 模块

因此必须：
1. 严格限制栈和堆内存
2. 禁用 WASM 提案特性（如 bulk-memory、reference-types）
3. 使用固定内存模型（无内存增长）

---

## 2. 功能点目的

### 2.1 配置项逐行解析

```toml
[target.wasm32-unknown-unknown]
rustflags = [
  "-C", "link-arg=-z",
  "-C", "link-arg=stack-size=8192",           # 8KB 栈空间
  "-C", "link-arg=--initial-memory=131072",   # 128KB 初始内存
  "-C", "link-arg=--max-memory=131072",       # 128KB 最大内存（固定）
  "-C", "target-feature=-bulk-memory,-nontrapping-fptoint,-sign-ext,-reference-types,-multivalue,-mutable-globals",
]
```

| 参数 | 值 | 目的 |
|------|-----|------|
| `stack-size` | 8192 (8KB) | 限制 WASM 栈大小，防止栈溢出耗尽 ESP32 内存 |
| `initial-memory` | 131072 (128KB) | 预分配固定内存，避免运行时分配开销 |
| `max-memory` | 131072 (128KB) | 禁止内存增长，确保内存使用可预测 |
| `target-feature` | 禁用多个特性 | 确保与 WASM3 解释器和 ESP32 的兼容性 |

### 2.2 禁用的 WASM 特性说明

| 特性 | 说明 | 禁用原因 |
|------|------|----------|
| `bulk-memory` | 批量内存操作指令 | WASM3 可能不支持，且增加代码体积 |
| `nontrapping-fptoint` | 非陷阱浮点转整数 | 避免非标准行为 |
| `sign-ext` | 符号扩展指令 | 保持基础 WASM 兼容性 |
| `reference-types` | 引用类型（externref 等） | WASM3 不支持 |
| `multivalue` | 多返回值 | 增加复杂性，非必需 |
| `mutable-globals` | 可变全局变量 | 潜在安全风险 |

### 2.3 与 Cargo.toml 的协同

`Cargo.toml` 中的配置与 `.cargo/config.toml` 形成完整编译策略：

```toml
[profile.release]
opt-level = "s"        # 优化体积（与配置文件的内存限制一致）
lto = true             # 链接时优化
codegen-units = 1      # 单代码生成单元（优化体积）
panic = "abort"        #  panic 时直接中止（无 unwinding 开销）
strip = true           # 剥离符号表
```

---

## 3. 具体技术实现

### 3.1 关键编译流程

```
Rust 源码 (lib.rs + 模块)
    ↓
rustc (target=wasm32-unknown-unknown)
    ↓
LLD 链接器 (使用 rustflags 参数)
    ↓
    - 设置栈大小: 8KB
    - 设置内存: 128KB 固定
    - 禁用高级特性
    ↓
WASM 模块 (.wasm)
    ↓
RVF 打包 (可选，通过 rvf.rs 模块)
    ↓
ESP32 部署 (HTTP /api/wasm/upload)
```

### 3.2 数据结构

#### 3.2.1 WASM 内存布局

根据配置，生成的 WASM 模块具有以下内存结构：

```
+------------------+
|    栈 (8KB)      |  ← 从内存顶部向下增长
+------------------+
|    堆 (动态)     |  ← 从数据段向上增长
+------------------+
|    数据段        |  ← 静态数据、全局变量
+------------------+
|    代码段        |  ← WASM 指令
+------------------+

总内存: 128KB (固定)
```

#### 3.2.2 核心状态结构

`lib.rs` 中的 `CombinedState` 展示了内存受限环境下的设计：

```rust
#[cfg(feature = "default-pipeline")]
struct CombinedState {
    gesture: gesture::GestureDetector,       // DTW 手势检测
    coherence: coherence::CoherenceMonitor,  // 相位相干性监测
    adversarial: adversarial::AnomalyDetector, // 异常检测
    frame_count: u32,
}
```

所有模块都使用 **固定大小的数组**（而非 Vec/Heap），确保无堆分配。

### 3.3 协议与接口

#### 3.3.1 Host API (从 ESP32 固件导入)

```rust
#[link(wasm_import_module = "csi")]
extern "C" {
    pub fn host_get_phase(subcarrier: i32) -> f32;
    pub fn host_get_amplitude(subcarrier: i32) -> f32;
    pub fn host_get_variance(subcarrier: i32) -> f32;
    pub fn host_get_bpm_breathing() -> f32;
    pub fn host_get_bpm_heartrate() -> f32;
    pub fn host_get_presence() -> i32;
    pub fn host_get_motion_energy() -> f32;
    pub fn host_get_n_persons() -> i32;
    pub fn host_get_timestamp() -> i32;
    pub fn host_emit_event(event_type: i32, value: f32);
    pub fn host_log(ptr: i32, len: i32);
    pub fn host_get_phase_history(buf_ptr: i32, max_len: i32) -> i32;
}
```

#### 3.3.2 导出到 Host 的生命周期函数

```rust
#[no_mangle]
pub extern "C" fn on_init() { ... }       // 模块加载时调用

#[no_mangle]
pub extern "C" fn on_frame(n_subcarriers: i32) { ... }  // 每 CSI 帧调用 (~20Hz)

#[no_mangle]
pub extern "C" fn on_timer() { ... }      // 定时器回调 (默认 1s)
```

### 3.4 编译命令

```bash
# 标准编译（使用配置文件中的 rustflags）
cargo build -p wifi-densepose-wasm-edge \
    --target wasm32-unknown-unknown \
    --release

# 独立模块编译（如 ghost_hunter）
cargo build --bin ghost_hunter \
    --target wasm32-unknown-unknown \
    --release \
    --no-default-features  # 禁用 default-pipeline 避免符号冲突
```

---

## 4. 关键代码路径与文件引用

### 4.1 配置文件位置

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── .cargo/
│   └── config.toml              # ← 本研究目标
├── Cargo.toml                   # crate 配置
├── Cargo.lock                   # 依赖锁定
├── src/
│   ├── lib.rs                   # 主库入口，Host API FFI
│   ├── gesture.rs               # DTW 手势检测
│   ├── coherence.rs             # 相位相干性
│   ├── adversarial.rs           # 异常/对抗检测
│   ├── rvf.rs                   # RVF 容器格式
│   ├── occupancy.rs             #  occupancy 检测
│   ├── vital_trend.rs           # 生命体征趋势
│   ├── intrusion.rs             # 入侵检测
│   ├── sig_*.rs                 # 信号智能模块 (6个)
│   ├── lrn_*.rs                 # 自适应学习模块 (4个)
│   ├── spt_*.rs                 # 空间推理模块 (3个)
│   ├── tmp_*.rs                 # 时序分析模块 (3个)
│   ├── ais_*.rs                 # AI 安全模块 (2个)
│   ├── qnt_*.rs                 # 量子启发模块 (2个)
│   ├── aut_*.rs                 # 自主系统模块 (2个)
│   ├── exo_*.rs                 # 异域研究模块 (9个)
│   ├── med_*.rs                 # 医疗模块 (5个)
│   ├── sec_*.rs                 # 安全模块 (5个)
│   ├── bld_*.rs                 # 楼宇智能模块 (5个)
│   ├── ret_*.rs                 # 零售模块 (5个)
│   ├── ind_*.rs                 # 工业模块 (5个)
│   ├── vendor_common.rs         # 供应商通用工具
│   └── bin/
│       └── ghost_hunter.rs      # 独立可执行示例
└── tests/
    ├── vendor_modules_test.rs   # 72+ 集成测试
    ├── vendor_modules_bench.rs  # 性能基准测试
    └── budget_compliance.rs     # 预算合规测试
```

### 4.2 关键代码引用

#### 4.2.1 配置文件生效点

配置文件中的 `rustflags` 在以下时刻生效：
- **编译时**: `cargo build` 读取 `.cargo/config.toml`
- **链接时**: LLD 使用 `link-arg` 参数生成 WASM 内存布局

#### 4.2.2 内存限制检查

代码中多处显式检查内存约束（与配置文件呼应）：

```rust
// lib.rs: on_frame 函数
let n_sc = if n_subcarriers < 0 { 0 } else { n_subcarriers as usize };
let max_sc = if n_sc > 32 { 32 } else { n_sc };  // 限制子载波处理数量

let mut phases = [0.0f32; 32];  // 固定数组，无堆分配
let mut amps = [0.0f32; 32];
```

#### 4.2.3 no_std 环境

```rust
#![cfg_attr(not(feature = "std"), no_std)]  // WASM 目标禁用 std
#![cfg_attr(target_arch = "wasm32", no_main)]  // WASM 无 main 函数

// panic 处理器（WASM 必需）
#[cfg(target_arch = "wasm32")]
#[panic_handler]
fn panic(_info: &core::panic::PanicInfo) -> ! {
    loop {}
}
```

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `libm` | 0.2 | `no_std` 数学函数（sinf, cosf, sqrtf 等） |
| `sha2` | 0.10 (optional) | RVF 构建哈希计算（仅 std 特性） |

### 5.2 外部系统交互

```
┌─────────────────────────────────────────────────────────────┐
│                        ESP32-S3                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │   CSI 固件   │───→│  WASM3 解释器 │←───│ 本 crate    │     │
│  │   (C 代码)   │    │             │    │ (.wasm 模块)│     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
│         │                   ↑                    │          │
│         │            Host API (导入)              │          │
│         │            - csi_get_phase              │          │
│         │            - csi_emit_event             │          │
│         │            - csi_log                    │          │
│         ↓                   │                    │          │
│  ┌─────────────┐            │           ┌─────────────┐     │
│  │  WiFi 射频   │            │           │  事件输出    │     │
│  │  硬件接口    │            └──────────→│  (JSON/二进制)│    │
│  └─────────────┘                       └─────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 与 Workspace 的关系

```toml
# rust-port/wifi-densepose-rs/Cargo.toml
exclude = [
    "crates/wifi-densepose-wasm-edge",  # 排除在 workspace 外
]
```

**原因**: 
- Workspace 默认使用宿主目标（x86_64/aarch64）
- 本 crate 需要 `wasm32-unknown-unknown` 目标
- 避免 `cargo test --workspace` 时编译失败

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| **栈溢出** | 高 | 8KB 栈对于深层递归或复杂算法可能不足 |
| **内存碎片** | 中 | 128KB 固定内存，堆分配（如使用 alloc）可能导致碎片 |
| **WASM3 兼容性** | 低 | 禁用了高级特性，但 WASM3 版本差异可能引发问题 |
| **调试困难** | 中 | `strip = true` 和 `panic = "abort"` 使调试信息丢失 |

### 6.2 边界条件

1. **子载波数量**: 代码硬编码最多处理 32 个子载波
2. **帧率**: 假设 CSI 数据 ~20Hz，模块必须在 50ms 内完成处理
3. **事件发射**: 通过 `host_emit_event` 向 ESP32 输出，受限于 Host 缓冲区

### 6.3 改进建议

#### 6.3.1 配置层面

```toml
# 建议：添加更多目标平台的配置
[target.wasm32-wasi]
rustflags = [
  # WASI 目标可使用更多内存（如果未来支持）
]

# 建议：条件编译优化
[profile.wasm-release]
inherits = "release"
opt-level = "z"        # 更激进的体积优化
panic = "abort"
lto = "fat"            # 全程序 LTO
```

#### 6.3.2 代码层面

1. **栈使用监控**: 添加栈使用检测
   ```rust
   // 在 on_frame 入口检查栈指针
   #[cfg(target_arch = "wasm32")]
   fn check_stack_usage() { ... }
   ```

2. **内存池分配器**: 如需动态分配，使用固定块分配器
   ```rust
   #[cfg(target_arch = "wasm32")]
   #[global_allocator]
   static ALLOCATOR: FixedBlockAllocator = ...;
   ```

3. **WASM 特性检测**: 运行时检测 Host 支持的特性
   ```rust
   // 在 on_init 中查询 Host API 版本
   pub fn host_get_api_version() -> i32;  // 新增导入函数
   ```

#### 6.3.3 构建流程

1. **自动化 WASM 大小检查**: CI 中验证 .wasm 文件 < 100KB
2. **RVF 签名集成**: 将 Ed25519 签名步骤集成到构建脚本
3. **多目标构建**: 同时构建 wasm32-unknown-unknown 和 wasm32-wasi

### 6.4 测试覆盖

当前测试策略：
- **单元测试**: 每个模块内置 `#[cfg(test)]` 测试
- **集成测试**: `tests/vendor_modules_test.rs` (72+ 测试)
- **性能测试**: `tests/vendor_modules_bench.rs` (1000 次迭代)
- **预算合规**: `tests/budget_compliance.rs` (L/S/H 三级时延预算)

**建议增加**:
- WASM 内存使用测试（验证 128KB 限制）
- 栈深度测试（验证 8KB 栈足够）
- ESP32 模拟器测试（使用 wasm3  crate 模拟 Host 环境）

---

## 7. 总结

`.cargo/config.toml` 是 `wifi-densepose-wasm-edge` crate 的关键配置，它：

1. **定义了 WASM 模块的内存模型**: 8KB 栈 + 128KB 固定内存
2. **确保 ESP32 兼容性**: 禁用不支持的 WASM 高级特性
3. **与代码设计协同**: 固定数组、no_std、panic=abort 等设计选择

该配置体现了资源受限嵌入式系统的典型权衡：**功能受限换取确定性和兼容性**。

---

*研究完成时间: 2026-04-05*  
*研究执行器: kimi (k2p5)*
