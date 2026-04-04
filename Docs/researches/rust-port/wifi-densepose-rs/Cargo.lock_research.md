# Cargo.lock 研究文档

## 文件基本信息

- **文件路径**: `rust-port/wifi-densepose-rs/Cargo.lock`
- **文件大小**: 8,826 行
- **Package 总数**: 818 个唯一 crate 包
- **Lockfile 版本**: version = 4 (Cargo 自动生成)
- **所属项目**: WiFi-DensePose Rust 移植版 - 基于 WiFi CSI 信号的人体姿态估计系统

---

## 1. 场景与职责

### 1.1 文件定位

`Cargo.lock` 是 Rust 生态系统的**依赖锁定文件**，由 Cargo 构建工具自动生成和维护。该文件在 `wifi-densepose-rs` 项目中承担以下核心职责：

1. **确定性构建**: 锁定所有直接和传递依赖的确切版本，确保跨环境构建结果一致
2. **可重现性**: 记录每个 crate 的精确版本号、来源 registry 和校验和 (checksum)
3. **依赖解析**: 完整记录 818 个 crate 的依赖关系图 (DAG)
4. **安全审计**: 提供完整的依赖清单，用于供应链安全分析

### 1.2 项目架构上下文

该 Cargo.lock 服务于一个**多 crate 工作空间 (Workspace)**，包含以下主要组件：

```
wifi-densepose-rs/
├── Cargo.toml (workspace root)
├── Cargo.lock (本文件)
└── crates/
    ├── wifi-densepose-core        # 核心类型与 trait
    ├── wifi-densepose-signal      # CSI 信号处理
    ├── wifi-densepose-nn          # 神经网络推理 (ONNX/PyTorch/Candle)
    ├── wifi-densepose-mat         # 大规模伤亡评估工具
    ├── wifi-densepose-sensing-server  # Axum Web 服务器
    ├── wifi-densepose-desktop     # Tauri v2 桌面应用
    ├── wifi-densepose-train       # 训练管道
    ├── wifi-densepose-hardware    # ESP32 硬件接口
    ├── wifi-densepose-wasm        # WebAssembly 支持
    └── ruv-neural/                # 神经网络子工作空间
        ├── ruv-neural-core
        ├── ruv-neural-signal
        ├── ruv-neural-mincut
        └── ... (共 11 个子 crate)
```

### 1.3 技术场景

该锁定文件支持以下技术场景：

| 场景 | 说明 |
|------|------|
| **WiFi CSI 信号处理** | 使用 `ndarray`, `rustfft`, `num-complex` 处理信道状态信息 |
| **神经网络推理** | 支持 ONNX Runtime (`ort`)、PyTorch (`tch`)、Candle 三后端 |
| **图算法** | `petgraph` + `ruvector-*` 系列 crate 用于 min-cut 和注意力机制 |
| **Web 服务** | `axum` + `tokio` + `tower-http` 提供 REST API 和 WebSocket |
| **桌面应用** | `tauri` + `wry` + `gtk` 构建跨平台 GUI |
| **嵌入式** | ESP32 支持通过 `serialport`、`pcap` 进行硬件通信 |

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 信号处理依赖组

```toml
# 来自 Cargo.lock 的关键依赖
ndarray = { version = "0.15", features = ["serde"] }
ndarray-linalg = { version = "0.16", features = ["openblas-static"] }
rustfft = "6.1"
num-complex = "0.4"
num-traits = "0.2"
```

**目的**: 
- `ndarray`: N 维数组处理，CSI 数据的核心数据结构
- `rustfft`: 快速傅里叶变换，用于频域特征提取
- `num-complex`: 复数运算，CSI 信号包含幅度和相位信息

#### 2.1.2 神经网络推理依赖组

```toml
# 多后端支持
ort = { version = "2.0.0-rc.11" }          # ONNX Runtime
tch = "0.14"                              # PyTorch 绑定
candle-core = "0.4"                       # HuggingFace Candle
candle-nn = "0.4"
safetensors = "0.4.5"                     # 安全模型格式
```

**目的**:
- 支持三种推理后端，可根据部署环境灵活选择
- `safetensors` 替代 pickle，防止模型文件被篡改

#### 2.1.3 Web 框架依赖组

```toml
axum = { version = "0.7", features = ["ws", "macros"] }
tower = { version = "0.4", features = ["full"] }
tower-http = { version = "0.5", features = ["cors", "trace", "compression-gzip"] }
hyper = { version = "1.1", features = ["full"] }
tokio = { version = "1.35", features = ["full"] }
```

**目的**:
- `axum`: 现代 Rust Web 框架，支持 WebSocket 实时数据流
- `tokio`: 异步运行时，处理高并发 CSI 数据流
- `tower`: 中间件栈，实现 CORS、压缩、日志等功能

#### 2.1.4 桌面应用依赖组

```toml
tauri = { version = "2", features = [] }
tauri-plugin-shell = "2"
tauri-plugin-dialog = "2"
wry = "0.54.2"                            # WebView 渲染引擎
gtk = "0.18.2"                            # Linux 原生 UI
```

**目的**:
- Tauri v2 架构：Rust 后端 + Web 前端 (React/Vite)
- 跨平台支持：Windows、macOS、Linux

### 2.2 内部 Workspace Crate

Cargo.lock 中记录的 16 个内部 crate：

| Crate | 版本 | 路径 | 功能 |
|-------|------|------|------|
| wifi-densepose-core | 0.3.0 | crates/wifi-densepose-core | 核心类型、错误处理、trait |
| wifi-densepose-signal | 0.3.0 | crates/wifi-densepose-signal | CSI 处理、特征提取 |
| wifi-densepose-nn | 0.3.0 | crates/wifi-densepose-nn | 神经网络推理抽象 |
| wifi-densepose-mat | 0.3.0 | crates/wifi-densepose-mat | 灾难幸存者检测 |
| wifi-densepose-sensing-server | 0.3.0 | crates/wifi-densepose-sensing-server | Web 服务器 |
| wifi-densepose-desktop | 0.3.0 | crates/wifi-densepose-desktop | 桌面 GUI |
| wifi-densepose-train | 0.3.0 | crates/wifi-densepose-train | 模型训练 |
| wifi-densepose-hardware | 0.3.0 | crates/wifi-densepose-hardware | 硬件接口 |
| wifi-densepose-wasm | 0.3.0 | crates/wifi-densepose-wasm | WASM 绑定 |
| wifi-densepose-wifiscan | 0.3.0 | crates/wifi-densepose-wifiscan | WiFi 扫描 |
| wifi-densepose-vitals | 0.3.0 | crates/wifi-densepose-vitals | 生命体征检测 |
| wifi-densepose-ruvector | 0.3.0 | crates/wifi-densepose-ruvector | 向量计算 |
| wifi-densepose-api | 0.3.0 | crates/wifi-densepose-api | API 定义 |
| wifi-densepose-cli | 0.3.0 | crates/wifi-densepose-cli | 命令行工具 |
| wifi-densepose-config | 0.3.0 | crates/wifi-densepose-config | 配置管理 |
| wifi-densepose-db | 0.3.0 | crates/wifi-densepose-db | 数据库抽象 |

---

## 3. 具体技术实现

### 3.1 数据结构

#### 3.1.1 Cargo.lock 条目结构

```toml
[[package]]
name = "crate-name"
version = "x.y.z"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "sha256:..."  # 仅 registry 依赖有
dependencies = [
 "dep1",
 "dep2",
]
```

#### 3.1.2 依赖来源分布

| 来源类型 | 数量 | 示例 |
|----------|------|------|
| crates.io registry | ~800 | `serde`, `tokio`, `axum` |
| 本地路径 (path) | 16 | `wifi-densepose-core` |
| Git (如有) | 0 | - |

### 3.2 关键依赖版本矩阵

#### 3.2.1 核心运行时

| Crate | 锁定版本 | 用途 |
|-------|----------|------|
| tokio | 1.35+ | 异步运行时 |
| serde | 1.0+ | 序列化 |
| anyhow | 1.0+ | 错误处理 |
| thiserror | 1.0+ / 2.0.18 | 自定义错误 |
| tracing | 0.1+ | 日志/追踪 |

#### 3.2.2 机器学习栈

| Crate | 锁定版本 | 用途 |
|-------|----------|------|
| ort | 2.0.0-rc.11 | ONNX Runtime |
| tch | 0.14 | PyTorch C++ API |
| candle-core | 0.4.1 | HuggingFace 推理框架 |
| ndarray | 0.15 | N 维数组 |
| gemm | 0.17.1 | 矩阵乘法 (Candle 依赖) |

#### 3.2.3 Web 技术栈

| Crate | 锁定版本 | 用途 |
|-------|----------|------|
| axum | 0.7.9 | Web 框架 |
| hyper | 1.8.1 | HTTP 实现 |
| tower | 0.4+ | 中间件抽象 |
| http | 1.4.0 | HTTP 类型 |

#### 3.2.4 桌面技术栈

| Crate | 锁定版本 | 用途 |
|-------|----------|------|
| tauri | 2.x | 桌面应用框架 |
| wry | 0.54.2 | WebView 引擎 |
| gtk | 0.18.2 | Linux UI |
| webkit2gtk | 2.x | WebKit 绑定 |

### 3.3 依赖冲突解决

Cargo.lock 中观察到的版本共存现象：

```toml
# bitflags 多版本共存
name = "bitflags"
version = "1.3.2"  # 旧版兼容

name = "bitflags"
version = "2.11.0" # 新版功能

# hashbrown 多版本
name = "hashbrown"
version = "0.12.3"  # 旧 API

name = "hashbrown"
version = "0.15.5"  # 新 API (foldhash)

# syn 多版本 (常见 proc-macro 依赖)
name = "syn"
version = "1.0.109"  # 旧宏处理

name = "syn"
version = "2.0.117"  # 新宏处理
```

**解决策略**: Cargo 通过名称+版本区分，允许同一 crate 多版本共存。

### 3.4 平台特定依赖

#### 3.4.1 Windows 支持

```toml
# Windows API 绑定
windows-sys = "0.59.0" / "0.61.2"
windows-targets = "0.52.6"
webview2-com = "0.37"          # Edge WebView2
winreg = "0.55.0"              # 注册表访问
```

#### 3.4.2 macOS/iOS 支持

```toml
# Apple 平台
objc2 = "0.6.2"                # Objective-C 运行时
block2 = "0.6.2"               # Block 闭包
core-foundation = "0.10.1"
```

#### 3.4.3 Linux 支持

```toml
# GTK/GIO 绑定
gtk = "0.18.2"
gio = "0.18.4"
glib = "0.18.5"
webkit2gtk = "2.x"
```

---

## 4. 关键代码路径与文件引用

### 4.1 依赖声明位置

| 文件 | 用途 |
|------|------|
| `Cargo.toml` (workspace root) | 定义 workspace 成员和共享依赖 |
| `crates/*/Cargo.toml` | 各 crate 的独立依赖声明 |
| `crates/ruv-neural/Cargo.toml` | 子工作空间配置 |

### 4.2 核心类型定义路径

```
crates/wifi-densepose-core/src/
├── lib.rs           # Crate 入口，prelude 导出
├── types.rs         # CsiFrame, PoseEstimate, Keypoint 等核心类型
├── traits.rs        # SignalProcessor, NeuralInference 等 trait
├── error.rs         # CoreError, CoreResult 错误类型
└── utils.rs         # 工具函数
```

### 4.3 信号处理实现路径

```
crates/wifi-densepose-signal/src/
├── lib.rs                   # 模块导出
├── csi_processor.rs         # CSI 数据预处理
├── phase_sanitizer.rs       # 相位解缠绕、平滑
├── features.rs              # 特征提取 (幅度、相位、相关、Doppler)
├── motion.rs                # 运动检测
├── spectrogram.rs           # 时频分析
└── ruvsense/                # RuVector 集成模块
    ├── pose_tracker.rs
    ├── coherence.rs
    └── ...
```

### 4.4 神经网络实现路径

```
crates/wifi-densepose-nn/src/
├── lib.rs           # 模块导出
├── inference.rs     # 推理引擎抽象
├── onnx.rs          # ONNX Runtime 后端
├── translator.rs    # 模型格式转换
├── densepose.rs     # DensePose 特定实现
└── tensor.rs        # 张量工具
```

### 4.5 关键外部 Crate 使用点

| Crate | 使用位置 | 功能 |
|-------|----------|------|
| `ndarray` | `types.rs:14`, `csi_processor.rs` | CSI 数据存储和处理 |
| `num-complex` | `types.rs:16` | 复数 CSI 样本 |
| `chrono` | `types.rs:14` | 时间戳处理 |
| `uuid` | `types.rs:17` | FrameId 生成 |
| `thiserror` | `error.rs` | 错误类型定义 |
| `serde` | 条件编译 feature | 序列化支持 |

---

## 5. 依赖与外部交互

### 5.1 外部 Registry 依赖

#### 5.1.1 ruvector 生态 (项目自有)

```toml
ruvector-mincut = "2.0.4"           # 图 min-cut 算法
ruvector-attn-mincut = "2.0.4"      # 注意力 + min-cut
ruvector-temporal-tensor = "2.0.4"  # 时序张量操作
ruvector-solver = "2.0.4"           # 稀疏求解器
ruvector-attention = "2.0.4"        # 注意力机制
ruvector-crv = "0.1.1"              # CRV (可能是自定义格式)
ruvector-gnn = "2.0.5"              # 图神经网络
```

#### 5.1.2 midstreamer 生态 (项目自有)

```toml
midstreamer-quic = "0.1.0"              # QUIC 传输
midstreamer-scheduler = "0.1.0"         # 任务调度
midstreamer-temporal-compare = "0.1.0"  # 时序比较
midstreamer-attractor = "0.1.0"         # 吸引子算法
```

### 5.2 系统依赖

#### 5.2.1 原生库依赖 (通过 -sys crate)

```toml
# OpenBLAS (通过 ndarray-linalg)
openblas-src = "0.10"          # 线性代数加速

# OpenSSL (间接依赖)
openssl = "0.10"               # TLS/加密

# SQLite (通过 sqlx)
libsqlite3-sys = "0.27"        # 嵌入式数据库

# PostgreSQL (通过 sqlx)
pq-sys = "0.6"                 # PostgreSQL 客户端
```

#### 5.2.2 构建时依赖

```toml
cc = "1.2.56"                  # C/C++ 编译器调用
pkg-config = "0.3"             # 系统库检测
cmake = "0.1"                  # CMake 项目构建
```

### 5.3 网络与协议

```toml
# HTTP/WebSocket
reqwest = "0.12"               # HTTP 客户端
tokio-tungstenite = "0.24"     # WebSocket 实现

# 序列化
serde_json = "1.0"
serde_yaml = "0.9"
ciborium = "0.2.2"             # CBOR 序列化
bincode = "2.0.1"              # 二进制序列化

# 网络底层
socket2 = "0.6.2"              # 底层 socket 控制
ipnet = "2.12.0"               # IP 网络类型
```

---

## 6. 风险、边界与改进建议

### 6.1 供应链风险

#### 6.1.1 预发布依赖

```toml
# 风险：使用 RC 版本
ort = "2.0.0-rc.11"            # ONNX Runtime Rust 绑定
```

**风险**: RC (Release Candidate) 版本 API 可能不稳定，存在 breaking change 风险。

**建议**: 
- 监控 `ort` 正式版发布
- 考虑锁定到具体 RC 版本避免自动升级
- 准备 fallback 到 Candle 或 tch 后端

#### 6.1.2 版本漂移

```toml
# 观察到的多版本共存
thiserror = "1.0.69" AND "2.0.18"
syn = "1.0.109" AND "2.0.117"
```

**风险**: 多版本共存增加编译时间和二进制体积。

**建议**:
- 定期运行 `cargo update` 统一依赖版本
- 使用 `cargo tree -d` 检测重复依赖

### 6.2 安全风险

#### 6.2.1 潜在漏洞检查点

| 类别 | 检查命令 | 建议频率 |
|------|----------|----------|
| 已知 CVE | `cargo audit` | CI 每次构建 |
| 许可证合规 | `cargo deny` | 发布前 |
| 未使用依赖 | `cargo udeps` | 每月 |

#### 6.2.2 高风险依赖类别

1. **网络相关**: `hyper`, `reqwest`, `tokio-tungstenite` - 需关注安全公告
2. **加密相关**: `sha2`, `hmac`, `aes` - 确保使用最新补丁版本
3. **解析器**: `html5ever`, `cssparser` - 防范恶意输入导致的 DoS

### 6.3 构建性能边界

#### 6.3.1 编译时间影响因素

```toml
# 重型依赖 (编译时间长)
tch = "0.14"                   # PyTorch 绑定 (需下载 libtorch)
ort = "2.0.0-rc.11"            # ONNX Runtime (原生库编译)
gtk = "0.18.2"                 # GTK 绑定 (系统库依赖)
tauri = "2.x"                  # 桌面框架 (多重重导出)
```

**优化建议**:
- 使用 `sccache` 缓存编译产物
- CI 中使用 `Swatinem/rust-cache` action
- 考虑将 `tch` 设为可选 feature

#### 6.3.2 二进制体积

**Release 配置** (来自 workspace Cargo.toml):

```toml
[profile.release]
lto = true                     # 链接时优化
codegen-units = 1              # 单代码生成单元 (优化更好，编译更慢)
panic = "abort"                # 移除 panic 处理代码
strip = true                   # 移除符号表
opt-level = 3                  # 最高优化级别
```

### 6.4 平台兼容性边界

#### 6.4.1 已知限制

| 平台 | 限制 |
|------|------|
| ESP32 | `wifi-densepose-wasm-edge` 单独构建，排除在 workspace 外 |
| Windows | 需要 WebView2 运行时 |
| Linux | 需要 GTK3 和 WebKit2GTK 开发包 |
| macOS | 需要 Xcode 命令行工具 |

#### 6.4.2 条件编译使用

```rust
// 来自 wifi-densepose-desktop/Cargo.toml
[target.'cfg(unix)'.dependencies]
libc = "0.2"                   # Unix 信号处理
```

### 6.5 改进建议

#### 6.5.1 短期 (1-2 周)

1. **依赖审计**
   ```bash
   cargo install cargo-audit
   cargo audit
   ```

2. **版本统一**
   ```bash
   cargo tree -d | grep -E "^\w"  # 查找重复依赖
   ```

3. **锁定文件维护**
   ```bash
   # 定期更新以获取安全补丁
   cargo update
   ```

#### 6.5.2 中期 (1-3 个月)

1. **Feature 优化**
   - 将重型依赖 (`tch`, `ort`) 设为默认关闭的可选 feature
   - 为不同部署场景提供 `minimal`, `full`, `cuda` feature 集

2. **依赖隔离**
   ```toml
   # 建议：将桌面和服务器依赖分离
   [workspace.dependencies]
   # 核心依赖 (所有 crate)
   core-deps = { serde = "1.0", thiserror = "1.0" }
   
   # 桌面专用
   desktop-deps = { tauri = "2", wry = "0.54" }
   
   # 服务器专用  
   server-deps = { axum = "0.7", sqlx = "0.7" }
   ```

3. **Vendor 缓存**
   - 考虑使用 `cargo vendor` 创建离线构建包
   - 为 CI 配置依赖缓存

#### 6.5.3 长期 (3-6 个月)

1. **自定义 Registry 镜像**
   - 建立内部 crates.io 镜像，防止供应链攻击
   - 审计所有依赖的源码

2. **依赖替代评估**
   - 评估 `ort` 替代方案：`tract-onnx`, `candle-onnx`
   - 评估 `tch` 替代方案：纯 Rust 实现

3. **WASM 优化**
   - 当前 `wifi-densepose-wasm-edge` 排除在 workspace 外
   - 考虑使用 `wasm-workspace` 模式统一构建

---

## 7. 附录

### 7.1 依赖统计

```
总 Package 数: 818
内部 Workspace Crate: 16
外部 Registry Crate: ~802

按来源分类:
- crates.io: ~800
- 本地路径: 16
- Git: 0

按类型分类 (估算):
- 核心运行时: 50+
- 信号处理/ML: 30+
- Web/网络: 40+
- 桌面/GUI: 60+
- 测试/开发: 20+
- 系统/平台: 100+
- 宏/过程宏: 50+
- 工具/辅助: 400+
```

### 7.2 关键版本锁定详情

```toml
# Cargo.lock 版本 4 格式示例
[[package]]
name = "wifi-densepose-core"
version = "0.3.0"
dependencies = [
 "chrono",
 "ndarray",
 "num-complex",
 "num-traits",
 "serde",
 "thiserror",
 "uuid",
]

[[package]]
name = "serde"
version = "1.0.217"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "02fc4265df1d5954f0fb399c2b17c1d7563..."
dependencies = [
 "serde_derive",
]
```

### 7.3 相关文档

- [Rust Cargo Book - Cargo.lock](https://doc.rust-lang.org/cargo/guide/cargo-toml-vs-cargo-lock.html)
- [WiFi-DensePose Architecture Docs](../../docs/adr/)
- [Workspace Cargo.toml](../../rust-port/wifi-densepose-rs/Cargo.toml)

---

*文档生成时间: 2026-04-05*
*研究执行器: kimi (model=k2p5)*
