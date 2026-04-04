# Research: `wifi-densepose-wasm-edge/.cargo/config.toml`

## Executive Summary

该配置文件是 WiFi-DensePose 项目 WASM Edge 模块的 Cargo 构建配置，专门针对 `wasm32-unknown-unknown` 目标平台。它定义了关键的链接器参数，用于控制 WASM 模块的内存布局、栈大小和特性集，确保生成的模块能够在 ESP32-S3 的 WASM3 解释器上高效、安全地运行。

---

## 1. 场景与职责

### 1.1 应用场景

该配置文件服务于 **ADR-040 Tier 3 架构**：
- **目标平台**: ESP32-S3 微控制器（Xtensa LX7 双核，512KB SRAM）
- **运行时**: WASM3 解释器（轻量级 WebAssembly 运行时）
- **编译目标**: `wasm32-unknown-unknown`（无宿主环境的裸 WASM）
- **模块类型**: 热加载式 CSI（Channel State Information）感知算法模块

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **内存约束** | 固定 128KB 线性内存，匹配 ESP32-S3 的内存限制 |
| **栈管理** | 8KB 栈空间，平衡递归算法需求与内存限制 |
| **特性禁用** | 关闭 WASM 高级特性，确保 WASM3 兼容性 |
| **链接控制** | 通过 `link-arg` 直接控制 LLVM 链接器行为 |

### 1.3 架构定位

```
┌─────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose Stack                     │
├─────────────────────────────────────────────────────────────┤
│  Tier 1: CSI Data Collection (ESP32 C Firmware)            │
│  Tier 2: DSP Preprocessing   (ESP32 C/C++)                 │
│  Tier 3: WASM Edge Modules   ←── 本配置服务的目标层        │
│         ├─ gesture.rs        (DTW 手势识别)                │
│         ├─ coherence.rs      (相干性监测)                  │
│         ├─ adversarial.rs    (异常检测)                    │
│         ├─ 24+ vendor modules (ADR-041 扩展模块)           │
│         └─ ... 67个 Rust 源文件                           │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 配置项详解

```toml
[target.wasm32-unknown-unknown]
rustflags = [
  "-C", "link-arg=-z",                    # 链接器标志前缀
  "-C", "link-arg=stack-size=8192",       # 栈大小: 8KB
  "-C", "link-arg=--initial-memory=131072", # 初始内存: 128KB
  "-C", "link-arg=--max-memory=131072",   # 最大内存: 128KB (固定)
  "-C", "link-arg=--target-feature=-bulk-memory,-nontrapping-fptoint,-sign-ext,-reference-types,-multivalue,-mutable-globals",
]
```

### 2.2 各参数目的

#### Stack Size (8192 = 8KB)
- **目的**: 限制 WASM 模块的调用栈深度
- **背景**: 
  - 默认栈大小（1MB）远超 ESP32-S3 的 512KB SRAM
  - 模块使用递归算法（如 DTW 动态时间规整）需要适度栈空间
  - 8KB 足够支持 `gesture.rs` 中 `dtw_distance()` 的 2400 元素栈数组
- **风险**: 栈溢出会导致 WASM3 运行时崩溃

#### Initial Memory (131072 = 128KB)
- **目的**: 设置 WASM 线性内存的初始大小
- **计算**: 128KB = 2 个 WASM 内存页（每页 64KB）
- **背景**:
  - 模块使用静态全局状态（如 `STATE: CombinedState`）
  - 67 个算法模块的代码+数据需要约 80-100KB
  - 预留 20-30KB 用于堆分配（如 `Vec` 动态数组）

#### Max Memory (131072 = 128KB)
- **目的**: 固定内存上限，禁用内存增长
- **关键决策**: 
  - `initial == max` 表示**固定内存布局**
  - 避免运行时 `memory.grow` 操作，提升确定性
  - 符合 ESP32 静态内存分配的最佳实践

#### Target Feature 禁用列表

| 禁用的特性 | 说明 | 禁用原因 |
|-----------|------|---------|
| `bulk-memory` | 批量内存操作（`memory.copy/fill`） | WASM3 可能不支持 |
| `nontrapping-fptoint` | 非陷阱浮点转整数 | 避免隐式行为差异 |
| `sign-ext` | 符号扩展指令 | 基础 WASM MVP 兼容性 |
| `reference-types` | 引用类型（`externref`） | WASM3 不支持 |
| `multivalue` | 多返回值 | 简化 FFI 边界 |
| `mutable-globals` | 可变全局变量导入 | 安全沙箱考虑 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 构建流程
```bash
# 完整构建命令（来自 lib.rs 文档注释）
cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown --release

# 该命令触发以下流程：
# 1. Cargo 读取 .cargo/config.toml 获取 rustflags
# 2. rustc 使用指定标志编译每个 crate
# 3. LLVM 链接器应用 -z 参数生成 .wasm 文件
# 4. 输出: target/wasm32-unknown-unknown/release/wifi_densepose_wasm_edge.wasm
```

#### 内存布局（运行时）
```
WASM Linear Memory (128KB)
┌─────────────────────────────┐ 0x00000
│  Stack (8KB, grows down)    │
│  ↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓    │
├─────────────────────────────┤ 0x02000
│  Static Data                │
│  - CombinedState (~500B)    │
│  - GestureDetector (~2KB)   │
│  - 67 modules static data   │
├─────────────────────────────┤ ~0x18000
│  Heap (grows up)            │
│  - Vec allocations          │
│  - Temporary buffers        │
├─────────────────────────────┤
│  Free space (~20KB)         │
└─────────────────────────────┘ 0x20000 (128KB)
```

### 3.2 数据结构

#### 核心状态结构（占用静态内存）
```rust
// lib.rs:585-594
#[cfg(feature = "default-pipeline")]
struct CombinedState {
    gesture: gesture::GestureDetector,       // ~2KB
    coherence: coherence::CoherenceMonitor,  // ~256B
    adversarial: adversarial::AnomalyDetector, // ~512B
    frame_count: u32,                        // 4B
}
// Total: ~3KB per CombinedState instance
```

#### 栈上临时数组（gesture.rs）
```rust
// gesture.rs:196-200
const MAX_N: usize = MAX_WINDOW_LEN;    // 60
const MAX_M: usize = MAX_TEMPLATE_LEN;  // 40
let mut cost = [[f32::MAX; MAX_M]; MAX_N]; // 60×40×4B = 9.6KB
```
**注意**: 9.6KB 临时数组接近 8KB 栈限制，实际通过 `dtw_distance` 的局部调用使用，不会同时全部分配。

### 3.3 协议与接口

#### Host-WASM FFI 协议
```rust
// lib.rs:146-184
#[link(wasm_import_module = "csi")]
extern "C" {
    #[link_name = "csi_get_phase"] pub fn host_get_phase(subcarrier: i32) -> f32;
    #[link_name = "csi_get_amplitude"] pub fn host_get_amplitude(subcarrier: i32) -> f32;
    #[link_name = "csi_emit_event"] pub fn host_emit_event(event_type: i32, value: f32);
    // ... 共 11 个导入函数
}
```

#### 模块生命周期
```rust
// 导出到主机的标准入口点
#[no_mangle] pub extern "C" fn on_init()           // 模块加载时调用
#[no_mangle] pub extern "C" fn on_frame(n_sc: i32) // 每 CSI 帧 (~20Hz)
#[no_mangle] pub extern "C" fn on_timer()          // 定时器 (~1Hz)
```

---

## 4. 关键代码路径与文件引用

### 4.1 配置文件本身
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/.cargo/config.toml
```

### 4.2 直接依赖文件

| 文件 | 作用 | 与本配置的关系 |
|------|------|---------------|
| `Cargo.toml` | 包定义、依赖、编译 profile | 定义 `crate-type = ["cdylib", "rlib"]`，影响链接输出 |
| `src/lib.rs` | 主库入口、FFI 绑定、事件类型定义 | 使用 `no_std`，依赖配置的内存布局 |
| `src/gesture.rs` | DTW 手势识别 | 大栈数组使用者，受 stack-size 限制 |
| `src/coherence.rs` | 相干性监测 | 实时性关键模块 |
| `src/adversarial.rs` | 异常检测 | 安全关键模块 |
| `src/bin/ghost_hunter.rs` | 独立二进制示例 | 同样使用该配置构建 |

### 4.3 工作空间配置

```toml
# ../../Cargo.toml (workspace root)
[workspace]
exclude = [
    "crates/wifi-densepose-wasm-edge",  # 被排除在工作空间外
]
```

**关键设计**: 该 crate 被**显式排除**在工作空间外，因为：
1. 它使用 `no_std` 而其他 crate 使用 `std`
2. 目标三元组不同（`wasm32-unknown-unknown` vs 宿主目标）
3. 需要单独构建，避免 `cargo test --workspace` 失败

### 4.4 测试文件

| 文件 | 测试类型 | 说明 |
|------|---------|------|
| `tests/vendor_modules_test.rs` | 功能测试 | 72+ 测试覆盖 24 个 vendor 模块 |
| `tests/budget_compliance.rs` | 性能测试 | 验证 L(<2ms)/S(<5ms)/H(<10ms) 预算合规 |
| `tests/vendor_modules_bench.rs` | 基准测试 | 模块性能基准 |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖

```toml
# Cargo.toml 关键依赖
[dependencies]
libm = "0.2"           # no_std 数学库（sinf, cosf, sqrtf 等）
sha2 = { version = "0.10", optional = true, default-features = false }  # RVF 构建哈希

[features]
default = ["default-pipeline"]
std = ["sha2/std"]     # 主机测试时启用
```

### 5.2 运行时依赖（ESP32 主机）

```
ESP32-S3 Firmware (C/C++)
├── CSI Driver (ESP-IDF)
├── WASM3 Runtime
│   ├── Memory: 128KB linear memory (本配置定义)
│   ├── Stack: 8KB (本配置定义)
│   └── Import resolver: "csi" 模块
└── HTTP API (/api/wasm/upload)
```

### 5.3 RVF 容器格式

```rust
// src/rvf.rs:9-12
// Binary Layout:
// [Header: 32 bytes][Manifest: 96 bytes][WASM: N bytes][Signature: 0|64 bytes]
```

WASM 模块通过 RVF（RuVector Format）容器打包：
- `RVF_HEADER_SIZE = 32`
- `RVF_MANIFEST_SIZE = 96`
- `RVF_SIGNATURE_LEN = 64`

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### R1: 栈溢出风险（中等）
- **症状**: `gesture.rs` 的 `dtw_distance` 使用 9.6KB 临时数组
- **触发条件**: 深层递归调用 + 大模板匹配
- **缓解**: 当前 8KB 栈实际可能溢出，需验证
- **建议**: 增加栈大小至 16KB 或将数组移至堆

#### R2: 内存碎片（低）
- **症状**: 固定 128KB 内存，长期运行可能产生碎片
- **缓解**: 模块设计使用固定大小数组，避免频繁分配
- **监控**: 通过 `memory_limit_kb` 字段在 manifest 中声明

#### R3: WASM3 兼容性（低）
- **症状**: 禁用的特性列表基于 WASM3 v0.4.x
- **风险**: WASM3 更新可能支持新特性，配置过于保守
- **建议**: 定期评估 WASM3 版本更新

### 6.2 边界条件

| 边界 | 当前值 | 限制来源 |
|------|--------|---------|
| 最大子载波数 | 32 | `MAX_SC` 常量（多文件） |
| 最大手势模板长度 | 40 | `gesture.rs` |
| 最大观察窗口 | 60 | `gesture.rs` |
| 事件类型范围 | 0-899 | `event_types` 模块定义 |
| 模块预算等级 | L/S/H | `budget_compliance.rs` 定义 |

### 6.3 改进建议

#### S1: 栈大小优化（高优先级）
```toml
# 建议修改
"-C", "link-arg=stack-size=16384",  # 16KB 提供更安全余量
```
**理由**: 
- `dtw_distance` 的 9.6KB 数组 + 调用帧开销 > 8KB
- 其他模块也可能有类似栈使用模式

#### S2: 内存池预分配（中优先级）
```rust
// 建议添加全局内存池
static mut HEAP_POOL: [u8; 32768] = [0; 32768]; // 32KB 预分配堆
```
**理由**: 避免运行时 `malloc` 碎片，提升确定性

#### S3: 配置文档化（低优先级）
```toml
# config.toml
# Stack size calculation:
# - gesture::dtw_distance: 60×40×4B = 9.6KB temp array
# - Call frame overhead: ~1KB
# - Safety margin: ~5KB
# Total: 16KB recommended
```

#### S4: 条件编译优化（中优先级）
```toml
# 为不同模块类型提供不同配置
[target.wasm32-unknown-unknown]
rustflags = [
  # ...基础配置
]

# 为 ghost_hunter 等独立二进制提供更大内存
[profile.ghost-hunter]
rustflags = [
  # ...16KB stack
]
```

### 6.4 验证清单

- [ ] 使用 `wasm-objdump -x` 验证内存段大小
- [ ] 在 ESP32-S3 实机测试栈深度
- [ ] 压力测试：连续运行 24 小时内存稳定性
- [ ] 预算合规测试：所有模块 P99 < 预算阈值

---

## 附录：相关代码片段

### A1: 完整配置文件
```toml
[target.wasm32-unknown-unknown]
rustflags = [
  "-C", "link-arg=-z",
  "-C", "link-arg=stack-size=8192",
  "-C", "link-arg=--initial-memory=131072",
  "-C", "link-arg=--max-memory=131072",
  "-C", "link-arg=--target-feature=-bulk-memory,-nontrapping-fptoint,-sign-ext,-reference-types,-multivalue,-mutable-globals",
]
```

### A2: 构建命令参考
```bash
# 默认管道
cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown --release

# 独立二进制（如 ghost_hunter）
cargo build --bin ghost_hunter --target wasm32-unknown-unknown --release

# 主机测试（启用 std）
cargo test -p wifi-densepose-wasm-edge --features std
```

### A3: 模块统计
- 源文件总数: 67 个 `.rs` 文件
- 核心模块: 6 个（gesture, coherence, adversarial, rvf, occupancy, vital_trend）
- ADR-041 扩展: 24 个 vendor 模块
- 医疗模块: 5 个
- 安全模块: 5 个
- 智能建筑: 5 个
- 零售/酒店: 5 个
- 工业/专用: 5 个
- 异域/研究: 12 个

---

*文档生成时间: 2026-04-05*
*研究范围: 代码、配置、测试、脚本（排除 README/docs/Docs）*
*执行器: kimi (k2p5)*
