# Cargo.toml 研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/Cargo.toml`
- **大小**: 1039 bytes
- **类型**: Rust 包清单文件

---

## 1. 场景与职责

### 1.1 定位与用途
`Cargo.toml` 是 Rust 项目的包清单（Package Manifest）文件，定义了：
- **包元数据**: 名称、版本、作者、许可证等标识信息
- **依赖声明**: 运行时和开发依赖及其版本约束
- **构建配置**: 编译特性（features）、构建配置文件、目标平台设置
- **发布配置**: crates.io 发布相关的关键词、分类、描述

### 1.2 项目上下文
此文件定义了 `wifi-densepose-wasm-edge` crate，这是 WiFi-DensePose 项目的 Rust 移植版本中的关键组件：

**架构位置**: ADR-040 Tier 3（WASM 边缘计算层）
**目标平台**: ESP32-S3 微控制器，通过 WASM3 解释器执行
**核心功能**: 提供可热加载的 WiFi CSI（Channel State Information）感知算法模块

### 1.3 设计目标
1. **嵌入式友好**: 支持 `no_std` 环境，最小化内存占用
2. **跨平台**: 同时支持 WASM 目标（生产）和原生目标（测试/构建）
3. **模块化**: 通过 feature flags 控制功能组合
4. **可验证**: 内置 RVF（RuVector Format）容器格式支持

---

## 2. 功能点目的

### 2.1 包元数据配置

```toml
[package]
name = "wifi-densepose-wasm-edge"
version = "0.3.0"
edition = "2021"
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
license = "MIT OR Apache-2.0"
repository = "https://github.com/ruvnet/wifi-densepose"
description = "WASM-compilable sensing algorithms for ESP32 edge deployment (ADR-040)"
keywords = ["wifi", "wasm", "sensing", "esp32", "dsp"]
categories = ["embedded", "wasm", "science"]
```

| 字段 | 值 | 用途 |
|------|-----|------|
| `name` | `wifi-densepose-wasm-edge` | crates.io 唯一标识，遵循 kebab-case 命名 |
| `version` | `0.3.0` | 语义化版本，主版本 0 表示预稳定 API |
| `edition` | `2021` | Rust 2021 版特性（闭包捕获规则、panic 宏等改进） |
| `license` | `MIT OR Apache-2.0` | 双许可证，Apache-2.0 提供专利保护 |
| `keywords` | wifi, wasm, sensing... | crates.io 搜索优化 |
| `categories` | embedded, wasm, science | crates.io 分类导航 |

### 2.2 库类型配置

```toml
[lib]
crate-type = ["cdylib", "rlib"]
```

| 类型 | 用途 | 输出格式 |
|------|------|----------|
| `cdylib` | C-compatible dynamic library | `.wasm`（WASM 目标）或 `.so`/`.dll`（原生目标） |
| `rlib` | Rust static library | `.rlib`，用于被其他 Rust crate 依赖 |

**设计意图**:
- `cdylib`: 生成 WASM 模块供 ESP32 的 WASM3 运行时加载
- `rlib`: 允许其他 Rust crate（如测试套件、构建工具）依赖本库

### 2.3 依赖管理

```toml
[dependencies]
# no_std math
libm = "0.2"
# SHA-256 for RVF build hash (optional, used by builder)
sha2 = { version = "0.10", optional = true, default-features = false }
```

#### libm（核心依赖）
- **用途**: 提供 `no_std` 环境下的数学函数
- **使用场景**: 
  - `sinf`, `cosf`：相量计算（coherence.rs）
  - `sqrtf`：L2 范数、距离计算
  - `fabsf`：DTW 距离计算
  - `atan2f`：相量角度计算
  - `expf`, `logf`：softmax、熵计算（sig_flash_attention.rs）

#### sha2（可选依赖）
- **用途**: 计算 RVF 容器格式的构建哈希
- **条件编译**: 仅在启用 `std` feature 时编译
- **配置**: `default-features = false` 避免引入 std 依赖

### 2.4 特性（Features）系统

```toml
[features]
default = ["default-pipeline"]
# Enable std for testing on host + RVF builder
std = ["sha2/std"]
# Include the default combined pipeline (gesture+coherence+adversarial) entry points.
# Disable this when building standalone module binaries (ghost_hunter, etc.)
default-pipeline = []
```

| Feature | 默认启用 | 用途 |
|---------|---------|------|
| `default-pipeline` | ✅ | 启用组合流水线（gesture + coherence + adversarial）的默认入口点 |
| `std` | ❌ | 启用标准库支持，用于主机测试和 RVF 构建工具 |

**使用场景矩阵**:

| 构建目标 | 推荐 Features | 说明 |
|---------|--------------|------|
| ESP32 WASM 生产构建 | `--no-default-features` | 最小体积，自定义入口点 |
| 主机单元测试 | `--features std` | 需要 std 支持测试框架 |
| 组合流水线模块 | `default-pipeline` | 使用 lib.rs 中的默认 on_frame |
| Ghost Hunter 独立模块 | `--no-default-features` | 避免符号冲突 |

### 2.5 发布优化配置

```toml
[profile.release]
opt-level = "s"        # Optimize for size
lto = true
codegen-units = 1
panic = "abort"
strip = true
```

| 选项 | 值 | 效果 | 理由 |
|------|-----|------|------|
| `opt-level` | `"s"` | 优化代码大小而非速度 | ESP32 存储有限（通常 < 1MB） |
| `lto` | `true` | 链接时优化，跨 crate 内联 | 减少 WASM 模块体积 |
| `codegen-units` | `1` | 单代码生成单元 | 最大化 LTO 效果，牺牲编译并行度 |
| `panic` | `"abort"` | panic 时立即终止 | 避免 unwinding 代码体积开销 |
| `strip` | `true` | 剥离符号信息 | 进一步减小二进制体积 |

**预期效果**: 相比默认 release 配置，WASM 输出体积可减少 30-50%。

---

## 3. 具体技术实现

### 3.1 条件编译架构

代码中通过 `cfg` 属性实现多目标支持：

```rust
// lib.rs
#![cfg_attr(not(feature = "std"), no_std)]  // 无 std 时禁用标准库
#![cfg_attr(not(target_arch = "wasm32"), allow(dead_code))]  // 非 WASM 时允许死代码

// 仅在 WASM 目标时编译
#[cfg(target_arch = "wasm32")]
#[link(wasm_import_module = "csi")]
extern "C" { /* host API imports */ }

// 仅在 std feature 启用时编译
#[cfg(feature = "std")]
pub mod builder { /* RVF 构建工具 */ }

// 仅在 default-pipeline feature 且 WASM 目标时编译
#[cfg(all(target_arch = "wasm32", feature = "default-pipeline"))]
#[no_mangle]
pub extern "C" fn on_frame(n_subcarriers: i32) { /* ... */ }
```

### 3.2 构建命令映射

| 命令 | 实际效果 | 使用场景 |
|------|---------|----------|
| `cargo build --target wasm32-unknown-unknown` | 默认 features，生成组合流水线 WASM | 标准部署 |
| `cargo build --target wasm32-unknown-unknown --no-default-features` | 无默认流水线，需自定义入口 | 独立模块 |
| `cargo build --features std` | 主机测试，启用 RVF 构建器 | 开发/测试 |
| `cargo test --features std` | 运行完整测试套件 | CI/本地验证 |

### 3.3 与 .cargo/config.toml 的协作

```toml
# .cargo/config.toml
[target.wasm32-unknown-unknown]
rustflags = [
  "-C", "link-arg=-z",
  "-C", "link-arg=stack-size=8192",      # 8KB 栈
  "-C", "link-arg=--initial-memory=131072",  # 128KB 初始内存
  "-C", "link-arg=--max-memory=131072",      # 128KB 最大内存
  "-C", "target-feature=-bulk-memory,...",   # 禁用 WASM 高级特性
]
```

Cargo.toml 的 `profile.release` 与 config.toml 的 `rustflags` 共同决定最终 WASM 模块的：
- **体积**: opt-level="s" + strip + LTO
- **内存布局**: 128KB 线性内存，8KB 栈
- **兼容性**: 禁用 WASM 高级特性以适配 WASM3

---

## 4. 关键代码路径与文件引用

### 4.1 文件依赖关系

```
Cargo.toml
├── src/lib.rs              # 主库入口，条件编译核心
│   ├── gesture.rs          # DTW 手势识别（使用 libm::fabsf）
│   ├── coherence.rs        # 相量相干性（使用 libm::{cosf,sinf,sqrtf,atan2f}）
│   ├── adversarial.rs      # 异常检测（使用 libm::fabsf）
│   ├── rvf.rs              # RVF 格式（sha2 条件编译）
│   ├── vendor_common.rs    # 共享工具（libm::{fabsf,sqrtf}）
│   └── ... 40+ 个模块
├── src/bin/ghost_hunter.rs # 独立二进制（--no-default-features）
├── tests/
│   ├── vendor_modules_test.rs  # 集成测试（需 std）
│   ├── budget_compliance.rs    # 性能测试（需 std）
│   └── vendor_modules_bench.rs # 基准测试
└── .cargo/config.toml      # WASM 构建配置
```

### 4.2 特性使用代码示例

#### default-pipeline 特性（lib.rs）
```rust
#[cfg(all(target_arch = "wasm32", feature = "default-pipeline"))]
static mut STATE: CombinedState = CombinedState::new();

#[cfg(feature = "default-pipeline")]
struct CombinedState {
    gesture: gesture::GestureDetector,
    coherence: coherence::CoherenceMonitor,
    adversarial: adversarial::AnomalyDetector,
    frame_count: u32,
}
```

#### std 特性（rvf.rs）
```rust
#[cfg(feature = "std")]
pub mod builder {
    use super::*;
    use sha2::{Digest, Sha256};  // 仅在 std 时可用
    
    pub fn build_rvf(wasm_data: &[u8], config: &RvfConfig) -> Vec<u8> {
        let mut hasher = Sha256::new();
        hasher.update(wasm_data);
        let hash: [u8; 32] = hasher.finalize().into();
        // ...
    }
}
```

#### no_std 路径（gesture.rs）
```rust
// 无 std 依赖，仅使用 libm
use libm::fabsf;

pub struct GestureDetector {
    window: [f32; MAX_WINDOW_LEN],  // 栈分配，无堆分配
    // ...
}

impl GestureDetector {
    pub const fn new() -> Self { /* 编译时常量构造 */ }
}
```

---

## 5. 依赖与外部交互

### 5.1 上游依赖

| 依赖 | 版本约束 | 来源 | 激活条件 |
|------|---------|------|---------|
| libm | `0.2` | crates.io | 始终 |
| sha2 | `0.10` | crates.io | `std` feature |

### 5.2 下游使用者

| 使用者 | 关系 | 使用方式 |
|--------|------|---------|
| ESP32 CSI Firmware | 运行时宿主 | 通过 WASM3 加载生成的 `.wasm` 或 `.rvf` |
| wifi-densepose-rs 工作区 | 同级 crate | 可能作为依赖引用 |
| 构建工具 | 开发依赖 | 使用 `std` + `builder` 模块生成 RVF 文件 |

### 5.3 平台兼容性

| 目标平台 | 支持状态 | 备注 |
|---------|---------|------|
| `wasm32-unknown-unknown` | ✅ 主要目标 | 生产部署目标 |
| `wasm32-wasi` | ⚠️ 未测试 | 可能需要调整 |
| `x86_64-unknown-linux-gnu` | ✅ 支持 | 开发和测试 |
| `aarch64-unknown-linux-gnu` | ✅ 支持 | 嵌入式 Linux 测试 |
| ESP32-S3 裸机 | ❌ 不支持 | 通过 WASM 间接支持 |

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

#### 风险 1: 版本约束过宽
- **问题**: `libm = "0.2"` 允许任何 0.2.x 版本
- **影响**: 可能意外引入破坏性变更（尽管概率低，libm 已稳定）
- **缓解**: 考虑锁定为 `"~0.2.16"` 或 `"=0.2.16"`

#### 风险 2: 特性组合爆炸
- **问题**: 当前仅 2 个 feature，但未来扩展可能导致组合测试负担
- **影响**: 2^n 种 feature 组合需要验证
- **缓解**: 
  - 使用 `cargo-hack` 测试所有 feature 组合
  - 文档化推荐的 feature 组合

#### 风险 3: 发布配置过于激进
- **问题**: `panic = "abort"` 导致无法捕获 panic
- **影响**: WASM 模块崩溃时难以调试
- **缓解**: 
  - 开发配置保留 unwinding：`[profile.dev] panic = "unwind"`
  - 添加日志输出辅助调试

### 6.2 边界条件

#### 内存限制
- **配置**: 128KB 线性内存（.cargo/config.toml）
- **边界**: 大型数组分配可能导致链接失败
- **示例**: `[[f32; 64]; 64]` = 16KB，多个此类数组可能超限

#### 栈深度
- **配置**: 8KB 栈（.cargo/config.toml）
- **边界**: 深层递归或大型栈数组可能导致栈溢出
- **现状**: 代码使用迭代而非递归，栈使用可控

#### 编译时间
- **因素**: `lto = true` + `codegen-units = 1`
- **影响**: Release 构建可能较慢
- **权衡**: 体积 vs 编译速度，嵌入式场景通常接受较慢构建

### 6.3 改进建议

#### 建议 1: 添加开发优化配置
```toml
[profile.dev]
opt-level = 1          # 保持一定优化，加快测试
panic = "unwind"       # 允许 panic 捕获

[profile.dev-opt]
inherits = "dev"
opt-level = 2          # 更快的开发测试版本
```

#### 建议 2: 细化 feature 依赖
```toml
[features]
default = ["default-pipeline"]
std = ["sha2/std"]
default-pipeline = ["gesture", "coherence", "adversarial"]
# 未来可添加更细粒度的模块控制
gesture = []
coherence = []
adversarial = []
```

#### 建议 3: 添加元数据字段
```toml
[package]
rust-version = "1.70"  # 声明 MSRV（最低支持 Rust 版本）
readme = "../../../README.md"  # 指向项目级 README
homepage = "https://wifi-densepose.io"  # 项目主页
```

#### 建议 4: 依赖版本锁定
```toml
[dependencies]
libm = "~0.2.16"  # 仅允许补丁版本更新
sha2 = { version = "~0.10.9", optional = true, default-features = false }
```

#### 建议 5: 添加构建脚本（如需）
```toml
[package]
build = "build.rs"  # 如需在构建时生成代码或检查环境
```

#### 建议 6: 文档化构建矩阵
在 README 或 BUILD.md 中添加：
```markdown
## 构建配置

| 场景 | 命令 | 输出 |
|------|------|------|
| 标准 WASM | `cargo build --target wasm32-unknown-unknown --release` | `target/wasm32-unknown-unknown/release/wifi_densepose_wasm_edge.wasm` |
| 独立模块 | `cargo build --bin ghost_hunter --target wasm32-unknown-unknown --release --no-default-features` | `target/.../ghost_hunter.wasm` |
| 单元测试 | `cargo test --features std` | - |
```

---

## 7. 总结

`Cargo.toml` 是 `wifi-densepose-wasm-edge` crate 的核心配置文件，成功实现了：

1. **双目标支持**: 通过 feature flags 同时支持 WASM 生产环境和原生测试环境
2. **体积优化**: 激进的 release 配置确保生成的 WASM 模块适合 ESP32 存储限制
3. **模块化设计**: 可选的 `default-pipeline` 允许构建独立模块而不产生符号冲突
4. **最小依赖**: 仅依赖 `libm`（核心）和可选的 `sha2`（构建工具）

关键设计决策：
- `no_std` 优先，确保嵌入式兼容性
- `cdylib` + `rlib` 双 crate-type 支持多场景使用
- 条件编译（`cfg`）实现代码的精确控制

未来演进方向：
- 细化 feature 粒度，支持按需编译特定算法模块
- 声明 MSRV 确保兼容性
- 添加更多构建配置文件优化开发体验
