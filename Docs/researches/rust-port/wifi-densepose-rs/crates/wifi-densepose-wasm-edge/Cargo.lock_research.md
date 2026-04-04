# Cargo.lock 研究文档

## 文件信息
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/Cargo.lock`
- **大小**: 2605 bytes
- **类型**: Cargo 依赖锁定文件

---

## 1. 场景与职责

### 1.1 定位与用途
`Cargo.lock` 是 Rust 包管理器 Cargo 自动生成的依赖锁定文件，用于：
- **确定性构建**: 记录项目依赖的确切版本，确保不同环境、不同时间构建结果一致
- **版本冻结**: 防止依赖自动升级导致的潜在兼容性问题
- **可复现性**: 使团队成员和 CI/CD 系统使用完全相同的依赖版本

### 1.2 项目上下文
此文件位于 `wifi-densepose-wasm-edge` crate 目录下，这是一个为 ESP32-S3 边缘设备编译的 WebAssembly 感知算法库。该 crate 是 WiFi-DensePose Rust 移植项目的一部分，实现了 ADR-040 架构中的 Tier 3 层（WASM 边缘计算）。

---

## 2. 功能点目的

### 2.1 依赖版本锁定
文件记录了以下关键依赖的确切版本：

| 包名 | 版本 | 用途 |
|------|------|------|
| `libm` | 0.2.16 | `no_std` 环境下的数学函数库（sinf, cosf, sqrtf 等） |
| `sha2` | 0.10.9 | SHA-256 哈希计算，用于 RVF 构建哈希 |
| `generic-array` | 0.14.7 | 泛型数组类型，支持 SHA-2 实现 |
| `typenum` | 1.19.0 | 编译时类型级数值计算 |
| `version_check` | 0.9.5 | 编译时 Rust 版本检测 |
| `digest` | 0.10.7 | 密码学摘要 trait |
| `block-buffer` | 0.10.4 | 块缓冲区实现 |
| `crypto-common` | 0.1.7 | 密码学通用 trait |
| `cfg-if` | 1.0.4 | 条件编译辅助宏 |
| `cpufeatures` | 0.2.17 | CPU 特性检测（用于 SHA-256 硬件加速） |
| `libc` | 0.2.182 | C 标准库绑定 |

### 2.2 校验和验证
每个依赖都包含 `checksum` 字段（SHA-256），用于：
- 验证下载的 crate 包完整性
- 防止供应链攻击（恶意包替换）
- 确保 crates.io 镜像一致性

### 2.3 依赖关系解析
文件通过 `dependencies` 数组显式记录依赖树：
```
wifi-densepose-wasm-edge v0.3.0
├── libm v0.2.16
└── sha2 v0.10.9 (optional)
    ├── cfg-if v1.0.4
    ├── cpufeatures v0.2.17
    │   └── libc v0.2.182
    └── digest v0.10.7
        ├── block-buffer v0.10.4
        │   └── generic-array v0.14.7
        │       └── typenum v1.19.0
        ├── crypto-common v0.1.7
        │   ├── generic-array v0.14.7 (*)
        │   └── typenum v1.19.0 (*)
        └── generic-array v0.14.7 (*)
```

---

## 3. 具体技术实现

### 3.1 文件格式规范
- **格式版本**: `version = 4`（Cargo.lock 格式第 4 版）
- **编码**: UTF-8 纯文本
- **语法**: TOML-like 自定义格式

### 3.2 关键数据结构

#### Package Entry 结构
```toml
[[package]]                    # 包声明开始标记
name = "sha2"                  # crate 名称
version = "0.10.9"             # 语义化版本
source = "registry+..."        # 来源（registry/git/path）
checksum = "..."               # SHA-256 校验和
dependencies = [               # 直接依赖列表
 "cfg-if",
 "cpufeatures",
 "digest",
]
```

#### 本地包定义
```toml
[[package]]
name = "wifi-densepose-wasm-edge"
version = "0.3.0"
dependencies = [
 "libm",
 "sha2",  # optional 依赖在 Cargo.toml 中声明，在 lock 中正常列出
]
```

### 3.3 版本解析策略
- **精确版本**: 使用 `=` 前缀表示精确匹配（本文件未使用）
- **兼容版本**: 默认使用 `^` 语义（兼容同一主版本）
- **锁定机制**: 一旦生成 lock 文件，Cargo 优先使用锁定版本而非解析新版本

### 3.4 与 Cargo.toml 的关系
| 文件 | 职责 | 修改时机 |
|------|------|----------|
| `Cargo.toml` | 声明依赖需求和版本约束 | 手动编辑，添加/移除依赖 |
| `Cargo.lock` | 记录实际解析的确切版本 | 自动更新（`cargo update`） |

---

## 4. 关键代码路径与文件引用

### 4.1 相关文件
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm-edge/
├── Cargo.toml          # 依赖声明源文件
├── Cargo.lock          # 本文件：锁定版本
└── src/
    ├── lib.rs          # 使用 libm 和 sha2
    └── rvf.rs          # SHA-256 用于构建哈希计算
```

### 4.2 代码中的依赖使用

#### libm 使用（src/lib.rs, src/gesture.rs, src/coherence.rs 等）
```rust
// gesture.rs
use libm::fabsf;

// coherence.rs  
use libm::{cosf, sinf, sqrtf, atan2f};
```

#### sha2 使用（src/rvf.rs，仅在 std feature 启用时）
```rust
#[cfg(feature = "std")]
pub mod builder {
    use sha2::{Digest, Sha256};
    
    pub fn build_rvf(wasm_data: &[u8], config: &RvfConfig) -> Vec<u8> {
        let mut hasher = Sha256::new();
        hasher.update(wasm_data);
        let hash: [u8; 32] = hasher.finalize().into();
        // ... 嵌入到 manifest
    }
}
```

### 4.3 构建流程中的角色
```bash
# 1. 读取 Cargo.lock 确定依赖版本
cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown

# 2. 下载缓存依赖（若不存在）
# ~/.cargo/registry/cache/index.crates.io-*/

# 3. 校验 checksum 匹配

# 4. 编译链接
```

---

## 5. 依赖与外部交互

### 5.1 crates.io 注册表
- **URL**: `registry+https://github.com/rust-lang/crates.io-index`
- **镜像**: 可通过 `$CARGO_REGISTRIES_CRATES_IO_INDEX` 配置国内镜像
- **本地缓存**: `~/.cargo/registry/`

### 5.2 可选依赖特性
`sha2` 依赖在 `Cargo.toml` 中声明为 optional：
```toml
[dependencies]
sha2 = { version = "0.10", optional = true, default-features = false }

[features]
std = ["sha2/std"]
```

这意味着：
- 默认构建（`--no-default-features`）不包含 sha2
- 启用 `std` feature 时才编译 sha2 及其依赖
- Cargo.lock 仍记录 sha2 版本，但实际可能不参与构建

### 5.3 跨平台影响
| 目标平台 | libm | sha2 |
|---------|------|------|
| `wasm32-unknown-unknown` | ✅ 必需 | ❌ 通常禁用 |
| `x86_64-unknown-linux-gnu` | ✅ 可选 | ✅ 测试/构建时使用 |

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

#### 风险 1: 依赖过时
- **问题**: `libc 0.2.182` 和 `libm 0.2.16` 可能不是最新版本
- **影响**: 可能缺少安全补丁或性能优化
- **缓解**: 定期运行 `cargo update` 并测试

#### 风险 2: 供应链攻击
- **问题**: 校验和仅验证下载包完整性，不验证代码安全性
- **影响**: 恶意 crate 发布可能导致安全问题
- **缓解**: 
  - 使用 `cargo vet` 或 `cargo audit` 审计依赖
  - 审查关键依赖（sha2, libm）的维护者信誉

#### 风险 3: 可选依赖膨胀
- **问题**: 即使不启用 `std` feature，lock 文件仍包含 sha2 依赖树
- **影响**: 增加依赖解析时间，混淆实际依赖关系
- **缓解**: 使用 `cargo tree -e no-dev` 查看实际激活的依赖

### 6.2 边界条件

#### 构建环境要求
- **Rust 版本**: 需要支持 Cargo.lock format v4（Rust 1.38+）
- **网络**: 首次构建需要访问 crates.io 或配置的镜像
- **磁盘空间**: 完整依赖缓存约需 50-100MB

#### 版本兼容性
```
# 检查依赖更新可用性
cargo outdated

# 输出示例（假设）:
# sha2  0.10.9 -> 0.10.10  (compatible)
# libm  0.2.16 -> 0.3.0    (potentially breaking)
```

### 6.3 改进建议

#### 建议 1: 定期依赖审计
```bash
# 安装审计工具
cargo install cargo-audit cargo-outdated

# 检查已知漏洞
cargo audit

# 检查更新
cargo outdated
```

#### 建议 2: 最小化依赖
- 评估 `sha2` 是否可以用更轻量的纯 Rust 实现替代
- 考虑使用 `sha2-asm` feature 在支持的平台启用汇编优化

#### 建议 3: 锁定文件管理
```bash
# CI/CD 中确保 lock 文件是最新的
cargo update --workspace --locked

# 发布前验证 lock 文件与 toml 一致
cargo generate-lockfile --locked
```

#### 建议 4: 文档化依赖用途
在 `Cargo.toml` 中添加注释说明每个依赖的用途：
```toml
[dependencies]
# no_std math functions for WASM target
libm = "0.2"
# SHA-256 for RVF build hash (optional, used by builder)
sha2 = { version = "0.10", optional = true, default-features = false }
```

---

## 7. 总结

`Cargo.lock` 是 `wifi-densepose-wasm-edge` crate 的依赖版本锁定文件，核心作用是确保 WASM 边缘计算模块的构建可复现性。文件记录了 11 个依赖包的精确版本和校验和，其中 `libm` 是 `no_std` WASM 构建的核心依赖，`sha2` 仅在启用 `std` feature 时用于 RVF 容器构建哈希。

该文件由 Cargo 自动生成和维护，开发者不应手动修改。建议定期使用 `cargo audit` 和 `cargo outdated` 检查依赖安全性和更新可用性。
