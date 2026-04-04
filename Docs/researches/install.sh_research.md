# install.sh 研究文档

## 场景与职责

`install.sh` 是 WiFi-DensePose 项目的交互式安装脚本，支持多种部署场景（profiles）的自动化安装。该脚本通过硬件检测、工具链识别和智能推荐，为用户提供最适合其环境的安装方案。

**核心职责：**
- 系统环境检测（OS、架构、内存、磁盘）
- 硬件能力评估（GPU、WiFi 设备、CSI 支持）
- 工具链自动检测（Python、Rust、Docker、Node.js、ESP-IDF）
- 多场景安装支持（8 种预定义 profiles）
- 依赖自动安装与构建执行

## 功能点目的

### 1. 系统检测 (`detect_system`)
**目的：** 识别目标平台的硬件和操作系统能力
- **OS 检测：** 支持 macOS 和 Linux，提取版本信息
- **架构识别：** 通过 `uname -m` 获取 CPU 架构
- **内存评估：** 检查 RAM 大小（推荐 8GB+，最低 4GB）
- **磁盘空间：** 验证可用空间（推荐 5GB+，最低 2GB）
- **GPU 检测：** 识别 NVIDIA CUDA 或 Apple Metal

### 2. 工具链检测 (`detect_toolchains`)
**目的：** 发现可用的开发工具链
- **Python：** 检测 Python 3.8+，验证 numpy/scipy/torch/fastapi
- **Rust：** 检测 rustc/cargo，获取版本信息
- **WASM：** 检查 wasm-pack 和 wasm32-unknown-unknown target
- **Docker：** 验证 Docker 和 Docker Compose 可用性
- **Node.js：** 检测 Node.js 和 npm（用于 UI 开发）
- **ESP-IDF：** 检测 ESP32 开发框架
- **系统库：** 检查 pkg-config、gcc、OpenBLAS

### 3. WiFi 硬件检测 (`detect_wifi_hardware`)
**目的：** 评估 CSI（Channel State Information）采集能力
- **Linux WiFi：** 检查 `/proc/net/wireless`、`iwconfig`、`ip link`
- **macOS WiFi：** 使用 `airport` 工具或 `networksetup`
- **USB 设备：** 检测 ESP32 串口设备（`/dev/ttyUSB*`, `/dev/ttyACM*`）
- **Intel 5300：** 检查 CSI 调试接口（`/sys/kernel/debug/ieee80211`）
- **CSI 能力评估：** 输出 RSSI/CSI/DensePose 支持等级

### 4. Profile 推荐 (`recommend_profile`)
**目的：** 基于检测结果智能推荐安装方案

**可用 Profiles：**
| Profile | 大小 | 用途 | 依赖 |
|---------|------|------|------|
| verify | ~5MB | 仅验证（Python + numpy + scipy） | Python |
| python | ~500MB | 完整 Python 流水线 | Python |
| rust | ~200MB | Rust 高性能流水线（~810x 加速） | Rust + OpenBLAS |
| browser | ~10MB | WASM 浏览器部署 | Rust + wasm-pack |
| iot | ~0.7MB | ESP32 传感器网格 | ESP-IDF |
| docker | ~1GB | Docker 部署 | Docker |
| field | ~62MB | WiFi-Mat 灾难响应套件 | Rust + WASM |
| full | - | 安装所有可用组件 | 所有依赖 |

### 5. 依赖安装 (`install_deps`)
**目的：** 根据选定 profile 安装必要的依赖
- **verify：** 安装 numpy + scipy（通过 requirements-lock.txt 或 pip）
- **python：** 安装 requirements.txt 依赖
- **rust：** 自动安装 Rust（通过 rustup），安装系统库（OpenBLAS）
- **browser：** 添加 wasm32 target，安装 wasm-pack
- **iot：** 检查 ESP-IDF，提供安装指南
- **docker：** 验证 Docker 环境

### 6. 构建执行 (`run_build`)
**目的：** 执行选定 profile 的构建流程
- **verify：** 运行 `./verify` 信任验证
- **python：** 创建 .env 文件，pip install -e .
- **rust：** `cargo build --release`，运行测试
- **browser：** `wasm-pack build --target web`
- **iot：** 构建 ESP32 aggregator
- **field：** 构建 WiFi-Mat 模块 + WASM

### 7. 安装后总结 (`post_install`)
**目的：** 提供清晰的后续操作指南
- 显示安装摘要（profile、OS、RAM、WiFi、GPU）
- 提供 profile 特定的下一步命令
- 显示 RVF 容器大小参考
- 提供文档和信任验证入口

## 具体技术实现

### 关键流程

```
main()
├── banner()                       # 显示欢迎横幅
├── detect_system()                # 步骤 1: 系统检测
├── detect_toolchains()            # 步骤 2: 工具链检测
├── detect_wifi_hardware()         # 步骤 3: WiFi 硬件检测
├── [if --check-only] exit         # 仅检查模式
├── recommend_profile()            # 步骤 4: Profile 推荐/选择
├── [confirm]                      # 用户确认
├── install_deps()                 # 步骤 5: 依赖安装
│   ├── install_verify_deps()
│   ├── install_python_deps()
│   ├── install_rust_deps()
│   ├── install_wasm_deps()
│   ├── install_iot_deps()
│   ├── install_field_deps()
│   └── check_docker_deps()
├── run_build()                    # 步骤 6: 构建执行
│   ├── build_verify()
│   ├── build_python()
│   ├── build_rust()
│   ├── build_wasm()
│   ├── build_rust_crate()
│   ├── build_wasm_field()
│   └── build_docker()
└── post_install()                 # 步骤 7: 安装后总结
```

### 数据结构

**全局状态变量：**
```bash
# 控制标志
PROFILE=""           # 选定的安装 profile
CHECK_ONLY=false     # 仅检查模式
VERBOSE=false        # 详细输出
SKIP_CONFIRM=false   # 跳过确认

# 硬件检测结果
HAS_PYTHON=false; PYTHON_CMD=""
HAS_RUST=false; RUST_VERSION=""
HAS_CARGO=false
HAS_WASM_PACK=false
HAS_WASM_TARGET=false
HAS_DOCKER=false
HAS_NODE=false
HAS_ESPIDF=false
HAS_GIT=false
HAS_GPU=false; GPU_INFO=""
HAS_WIFI=false; WIFI_IFACE=""
HAS_OPENBLAS=false
TOTAL_RAM_MB=0
DISK_FREE_MB=0
OS_TYPE=""
ARCH=""
```

**Profile 定义（索引数组，兼容 Bash 3.2）：**
```bash
profile_names=()
profile_names+=("verify")
profile_names+=("python")
profile_names+=("rust")
profile_names+=("browser")
profile_names+=("docker")
profile_names+=("iot")
profile_names+=("field")
profile_names+=("full")
```

### 命令与协议

**Rust 安装：**
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "${HOME}/.cargo/env"
```

**系统库安装（Linux）：**
```bash
# Debian/Ubuntu
sudo apt-get update -qq
sudo apt-get install -y -qq build-essential gfortran libopenblas-dev pkg-config

# Fedora/RHEL
sudo dnf install -y gcc gcc-fortran openblas-devel pkgconf

# macOS
brew install openblas
```

**WASM 构建：**
```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-pack
wasm-pack build crates/wifi-densepose-wasm --target web --release
```

**Rust 工作区构建：**
```bash
cd rust-port/wifi-densepose-rs
cargo build --release
cargo test --workspace
```

**WiFi 检测命令：**
```bash
# Linux
awk 'NR>2 {print $1}' /proc/net/wireless 2>/dev/null
iwconfig 2>/dev/null | grep -o '^\S*' | head -1
ip link show 2>/dev/null | grep -oP '^\d+: \K(wl\S+)'

# macOS
/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I
networksetup -listallhardwareports | awk '/Wi-Fi/{getline; print $2}'
```

## 关键代码路径与文件引用

### 脚本内部引用
| 函数 | 引用的外部文件/目录 |
|------|---------------------|
| `install_verify_deps` | `v1/requirements-lock.txt` |
| `install_python_deps` | `requirements.txt` |
| `build_verify` | `./verify` |
| `build_python` | `example.env`, `pyproject.toml` |
| `build_rust` | `rust-port/wifi-densepose-rs/` |
| `build_wasm` | `rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm/` |
| `build_rust_crate` | `rust-port/wifi-densepose-rs/Cargo.toml` |

### 相关文件清单
```
/home/sansha/Github/RuView/
├── install.sh                   # 本脚本
├── verify                       # 信任验证脚本
├── requirements.txt             # Python 依赖
├── pyproject.toml               # Python 项目配置
├── example.env                  # 环境变量模板
├── v1/
│   └── requirements-lock.txt    # 锁定依赖版本
└── rust-port/
    └── wifi-densepose-rs/       # Rust 工作区
        ├── Cargo.toml
        └── crates/
            ├── wifi-densepose-wasm/
            ├── wifi-densepose-hardware/
            └── wifi-densepose-mat/
```

## 依赖与外部交互

### 外部工具依赖
| 工具 | 用途 | 安装方式 |
|------|------|----------|
| Python 3.8+ | Python pipeline | 系统包管理器 |
| Rust | 高性能计算 | rustup |
| Docker | 容器化部署 | 官方安装脚本 |
| Node.js | UI 开发 | 系统包管理器 |
| ESP-IDF | ESP32 固件 | 官方安装指南 |
| wasm-pack | WASM 构建 | cargo install |

### 外部网络依赖
| 资源 | 用途 |
|------|------|
| https://sh.rustup.rs | Rust 安装 |
| crates.io | Rust 依赖 |
| pypi.org | Python 依赖 |
| npm registry | Node 依赖（间接） |

### 系统库依赖
| 库 | 用途 | 检测方式 |
|----|------|----------|
| OpenBLAS | 矩阵运算加速 | pkg-config 或文件检查 |
| pkg-config | 库路径发现 | command -v |
| gcc/cc | C 编译器 | command -v |

## 风险、边界与改进建议

### 已知风险

1. **权限提升风险**
   - 自动安装系统包时使用 `sudo`，可能在无密码 sudo 环境下造成风险
   - 建议：添加 `--no-sudo` 选项，提示用户手动安装

2. **网络依赖风险**
   - Rust 安装依赖外部网络（sh.rustup.rs）
   - 离线环境无法使用自动安装功能
   - 建议：添加 `--offline` 模式，使用本地缓存

3. **版本兼容风险**
   - ESP-IDF 版本检查不够严格（仅检查存在性）
   - Rust 版本未验证最低要求
   - 建议：添加版本号解析和比较

4. **错误处理局限**
   - 某些命令失败时仅显示警告，可能掩盖问题
   - 建议：添加 `--strict` 模式，任何错误都终止安装

### 边界条件

1. **操作系统边界**
   - macOS 版本检测依赖 `sw_vers`，旧版本可能不支持
   - Linux 发行版检测依赖 `/etc/os-release`，某些嵌入式系统可能缺失

2. **硬件边界**
   - WiFi 检测在虚拟机或容器中可能失效
   - GPU 检测仅支持 NVIDIA 和 Apple Metal，AMD/Intel GPU 被忽略

3. **架构边界**
   - ESP32 固件构建仅支持 ESP32-S3（硬编码）
   - WASM 构建假设 host 支持 wasm32 target

### 改进建议

1. **增强版本检查**
   ```bash
   # 建议添加版本比较函数
   version_ge() {
       [ "$(printf '%s\n' "$1" "$2" | sort -V | head -n1)" = "$2" ]
   }
   ```

2. **添加依赖缓存**
   ```bash
   # 建议添加本地缓存目录
   CACHE_DIR="${HOME}/.cache/wifi-densepose"
   mkdir -p "${CACHE_DIR}"
   ```

3. **改进 WiFi 检测**
   - 添加更多 CSI 芯片支持（Atheros、Broadcom）
   - 支持通过 `ethtool` 检测驱动能力

4. **增强错误报告**
   - 添加 `--diagnostic` 模式，收集系统信息用于问题报告
   - 生成安装日志摘要

5. **支持更多平台**
   - 添加 Windows 支持（WSL2 检测）
   - 添加 ARM64 特定优化

6. **Profile 扩展**
   - 添加 `minimal` profile（仅 CLI 工具）
   - 添加 `development` profile（包含调试符号和测试工具）
