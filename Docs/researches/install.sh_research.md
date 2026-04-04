# install.sh 深度研究文档

## 文件信息
- **路径**: `/home/sansha/Github/RuView/install.sh`
- **大小**: 37,056 bytes
- **类型**: Bash 安装脚本
- **用途**: WiFi-DensePose 多平台、多配置文件安装器

---

## 一、场景与职责

### 1.1 核心定位
`install.sh` 是 WiFi-DensePose 项目的**智能安装编排脚本**，具备硬件检测、环境诊断、依赖安装和构建编排的全流程能力。它实现了从裸机到可运行系统的自动化转换，支持 8 种不同的安装配置（profile）。

### 1.2 目标用户场景
| 用户类型 | 使用场景 | 推荐 Profile |
|---------|---------|-------------|
| **验证者** | 快速验证信号处理流水线 | `verify` |
| **Python 开发者** | 开发 API 和分析功能 | `python` |
| **Rust 开发者** | 高性能信号处理开发 | `rust` |
| **前端开发者** | 浏览器/WASM 部署 | `browser` |
| **IoT 开发者** | ESP32 固件开发 | `iot` |
| **DevOps** | Docker 容器化部署 | `docker` |
| **救援人员** | 灾难响应现场部署 | `field` |
| **全栈开发者** | 完整功能开发 | `full` |

### 1.3 执行模式
```bash
# 交互式（默认）
./install.sh

# 非交互式指定配置
./install.sh --profile rust --yes

# 仅检测硬件环境
./install.sh --check-only

# 详细输出
./install.sh --verbose
```

---

## 二、功能点目的

### 2.1 七步安装流程

```
┌─────────────────────────────────────────────────────────────┐
│  Step 1: System Detection      - 系统检测                    │
│  Step 2: Toolchain Detection   - 工具链检测                  │
│  Step 3: WiFi Hardware Detection - WiFi 硬件检测             │
│  Step 4: Profile Selection     - 配置选择/推荐               │
│  Step 5: Install Dependencies  - 安装依赖                    │
│  Step 6: Build                 - 构建                        │
│  Step 7: Post-Install Summary  - 安装后总结                  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 功能模块详解

#### 2.2.1 系统检测 (`detect_system`)
**目的**: 全面诊断目标系统的硬件和软件环境

**检测维度**:
| 维度 | 检测方法 | 输出示例 |
|------|---------|---------|
| 操作系统 | `uname`, `/etc/os-release` | "Linux: Ubuntu 22.04 LTS" |
| 架构 | `uname -m` | x86_64, arm64 |
| 内存 | `/proc/meminfo`, `sysctl hw.memsize` | "RAM: 16384 MB (recommended: 8192+)" |
| 磁盘 | `df -m` | "Disk: 50000 MB free" |
| GPU | `nvidia-smi`, Metal 检测 | "GPU: NVIDIA RTX 4090 (CUDA)" |

**阈值判断**:
- RAM ≥ 8192 MB: OK（推荐）
- RAM ≥ 4096 MB: WARN（最低要求）
- RAM < 4096 MB: WARN（低于最低要求）
- Disk ≥ 5000 MB: OK
- Disk ≥ 2000 MB: WARN

#### 2.2.2 工具链检测 (`detect_toolchains`)
**目的**: 检测开发工具链的可用性和版本

**检测工具链**:
| 工具链 | 检测命令 | 关键包检查 |
|--------|---------|-----------|
| Python | `python3 --version` | numpy, scipy, torch, fastapi |
| Rust | `rustc --version` | - |
| Cargo | `cargo --version` | - |
| WASM | `rustup target list --installed` | wasm32-unknown-unknown |
| wasm-pack | `wasm-pack --version` | - |
| Docker | `docker --version` | - |
| Node.js | `node --version` | - |
| ESP-IDF | `idf.py` 或 `~/esp/esp-idf` | - |
| 系统库 | `pkg-config`, `gcc` | OpenBLAS |

#### 2.2.3 WiFi 硬件检测 (`detect_wifi_hardware`)
**目的**: 检测 CSI（Channel State Information）采集能力

**Linux 检测方法**:
```bash
# 方法1: /proc/net/wireless
awk 'NR>2 {print $1}' /proc/net/wireless

# 方法2: iwconfig
iwconfig | grep -o '^\S*'

# 方法3: ip link
ip link show | grep -oP '^\d+: \K(wl\S+)'

# 方法4: USB 串口（ESP32）
ls /dev/ttyUSB* /dev/ttyACM*

# 方法5: Intel 5300 CSI 工具
ls /sys/kernel/debug/ieee80211/*/iwlwifi
```

**macOS 检测方法**:
```bash
# Airport 工具
/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I

# Networksetup
networksetup -listallhardwareports | awk '/Wi-Fi/{getline; print $2}'
```

**CSI 能力评估输出**:
```
CSI Capability Assessment:
  * RSSI-based presence detection: available (commodity WiFi)
  * Full CSI extraction: requires ESP32-S3 mesh or Intel 5300/Atheros NIC
  * DensePose estimation: requires 3+ ESP32 nodes or research-grade NIC
```

#### 2.2.4 配置推荐 (`recommend_profile`)
**目的**: 基于检测结果智能推荐安装配置

**推荐逻辑**:
```bash
if $HAS_RUST && $HAS_CARGO; then
    recommended="rust"      # Rust 是主要运行时
elif $HAS_PYTHON; then
    recommended="python"
else
    recommended="verify"
fi
```

**可用配置列表**:
| Profile | 大小 | 依赖要求 | 功能 |
|---------|------|---------|------|
| verify | ~5 MB | Python + numpy/scipy | 流水线验证 |
| python | ~500 MB | Python + 全量依赖 | API 服务器、感知、分析 |
| rust | ~200 MB | Rust 工具链 | 信号处理、API、CLI |
| browser | ~10 MB | Rust + wasm-pack | WASM 浏览器部署 |
| iot | ~0.7 MB | ESP-IDF | ESP32 传感器网络 |
| docker | ~1 GB | Docker | 容器化部署 |
| field | ~62 MB | Rust + WASM | WiFi-Mat 灾难响应 |
| full | - | 全部 | 完整功能 |

#### 2.2.5 依赖安装 (`install_deps`)
**目的**: 根据选定配置安装系统依赖

**安装函数映射**:
```bash
case "$PROFILE" in
    verify)   install_verify_deps ;;
    python)   install_verify_deps; install_python_deps ;;
    rust)     install_rust_deps ;;
    browser)  install_rust_deps; install_wasm_deps ;;
    iot)      install_rust_deps; install_iot_deps ;;
    docker)   check_docker_deps ;;
    field)    install_rust_deps; install_field_deps ;;
    full)     # 全部安装
esac
```

**Rust 安装（自动）**:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "${HOME}/.cargo/env"
```

**系统库自动安装**:
| 包管理器 | 安装命令 |
|---------|---------|
| apt | `apt-get install build-essential gfortran libopenblas-dev pkg-config` |
| dnf | `dnf install gcc gcc-fortran openblas-devel pkgconf` |
| brew | `brew install openblas` |

#### 2.2.6 构建 (`run_build`)
**目的**: 执行源代码编译

**构建目标**:
| Profile | 构建命令 | 输出 |
|---------|---------|------|
| verify | `./verify` | 验证结果 |
| python | `pip install -e .` | 可编辑安装包 |
| rust | `cargo build --release` | release 二进制 |
| browser | `wasm-pack build --target web` | WASM 包 |
| iot | `cargo build --package wifi-densepose-hardware` | ESP32 聚合器 |
| field | `wasm-pack build --features mat` | WiFi-Mat WASM |

#### 2.2.7 安装后总结 (`post_install`)
**目的**: 提供清晰的后续操作指引

**输出内容**:
- 安装配置、OS、RAM、WiFi、GPU 信息
- 针对配置的具体下一步命令
- RVF 容器大小参考
- 文档链接
- 信任验证命令

---

## 三、具体技术实现

### 3.1 全局状态管理

```bash
# 硬件检测结果（全局变量）
HAS_PYTHON=false; PYTHON_CMD=""
HAS_RUST=false; RUST_VERSION=""
HAS_CARGO=false
HAS_WASM_PACK=false
HAS_WASM_TARGET=false
HAS_DOCKER=false
HAS_NODE=false
HAS_ESPIDF=false
HAS_GPU=false; GPU_INFO=""
HAS_WIFI=false; WIFI_IFACE=""
HAS_OPENBLAS=false
TOTAL_RAM_MB=0
DISK_FREE_MB=0
OS_TYPE=""
ARCH=""
```

### 3.2 日志系统

```bash
# 分级彩色日志
log() { echo -e "$1" | tee -a "${INSTALL_LOG}"; }
step() { echo -e "\n${CYAN}[$1]${RESET} ${BOLD}$2${RESET}"; }
ok() { echo -e "  ${GREEN}OK${RESET}    $1"; }
warn() { echo -e "  ${YELLOW}WARN${RESET}  $1"; }
fail() { echo -e "  ${RED}FAIL${RESET}  $1"; }
info() { echo -e "  ${DIM}$1${RESET}"; }
need() { echo -e "  ${BLUE}NEED${RESET}  $1"; }
```

### 3.3 参数解析

```bash
while [[ $# -gt 0 ]]; do
    case "$1" in
        --profile)   PROFILE="$2"; shift 2 ;;
        --check-only) CHECK_ONLY=true; shift ;;
        --verbose)   VERBOSE=true; shift ;;
        --yes)       SKIP_CONFIRM=true; shift ;;
        --help|-h)   usage; exit 0 ;;
        *)           echo "Unknown option: $1"; usage; exit 1 ;;
    esac
done
```

### 3.4 关键数据结构

**CSI 能力评估矩阵**:
```
┌─────────────────────────┬─────────────────┬─────────────────┐
│ 能力等级                 │ 硬件要求          │ 功能范围         │
├─────────────────────────┼─────────────────┼─────────────────┤
│ RSSI 存在检测            │ 普通 WiFi 网卡    │ 人员存在感知      │
│ 完整 CSI 提取            │ ESP32-S3 / Intel 5300 │ 信道状态信息   │
│ DensePose 估计           │ 3+ ESP32 节点     │ 人体姿态估计      │
└─────────────────────────┴─────────────────┴─────────────────┘
```

---

## 四、关键代码路径与文件引用

### 4.1 外部依赖文件

| 文件路径 | 用途 | Profile |
|---------|------|---------|
| `verify` | 信任验证脚本 | verify |
| `requirements.txt` | Python 依赖 | python |
| `v1/requirements-lock.txt` | 锁定依赖 | verify |
| `pyproject.toml` | Python 包配置 | python |
| `example.env` | 环境模板 | python |
| `rust-port/wifi-densepose-rs/` | Rust 工作区 | rust, browser, iot, field |
| `firmware/esp32-csi-node/` | ESP32 固件 | iot |
| `docker/Dockerfile` | 容器定义 | docker |
| `.install.log` | 安装日志 | 全部 |

### 4.2 调用关系图

```
install.sh
├── detect_system()
│   ├── uname
│   ├── /etc/os-release
│   ├── /proc/meminfo
│   └── nvidia-smi / Metal
├── detect_toolchains()
│   ├── python3
│   ├── rustc / cargo
│   ├── wasm-pack
│   ├── docker
│   └── idf.py
├── detect_wifi_hardware()
│   ├── /proc/net/wireless
│   ├── iwconfig
│   ├── ip link
│   └── /dev/ttyUSB*
├── recommend_profile()
│   └── 交互式选择
├── install_deps()
│   ├── install_verify_deps() -> ./verify
│   ├── install_python_deps() -> requirements.txt
│   ├── install_rust_deps() -> rustup
│   ├── install_wasm_deps() -> wasm-pack
│   ├── install_iot_deps() -> ESP-IDF 指引
│   └── check_docker_deps() -> docker
├── run_build()
│   ├── build_verify() -> ./verify
│   ├── build_python() -> pip install
│   ├── build_rust() -> cargo build
│   ├── build_wasm() -> wasm-pack
│   └── build_docker() -> docker build
└── post_install()
    └── 输出后续步骤指引
```

---

## 五、依赖与外部交互

### 5.1 外部系统依赖

| 系统/服务 | 用途 | 交互方式 |
|----------|------|---------|
| **rustup.rs** | Rust 安装 | HTTPS 下载 |
| **crates.io** | Rust 包管理 | cargo |
| **PyPI** | Python 包管理 | pip |
| **npm registry** | Node 包（可选）| npm |
| **GitHub** | ESP-IDF 克隆 | git |

### 5.2 包管理器支持

| 系统 | 包管理器 | 支持状态 |
|------|---------|---------|
| Ubuntu/Debian | apt-get | ✅ 完全支持 |
| Fedora/RHEL | dnf | ✅ 完全支持 |
| macOS | Homebrew | ✅ 完全支持 |
| 其他 | - | ⚠️ 需手动安装 |

### 5.3 网络依赖

```bash
# 安装 Rust 需要网络
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs

# pip 安装需要 PyPI
pip install -r requirements.txt

# cargo 构建需要 crates.io
cargo build --release

# wasm-pack 安装需要网络
cargo install wasm-pack
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 高风险
| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| 网络中断导致安装失败 | 工具链安装不完整 | 增加离线模式/镜像源配置 |
| sudo 权限要求 | 企业环境受限 | 检测权限并引导手动安装 |
| 系统库冲突 | 编译失败 | 隔离环境（venv、conda）|

#### 中风险
| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| 版本漂移 | 构建不一致 | 锁定文件（Cargo.lock、requirements-lock.txt）|
| 磁盘空间不足 | 构建失败 | 前置磁盘空间检查 |
| 交叉编译复杂 | IoT 构建困难 | 提供预编译二进制 |

### 6.2 边界限制

1. **OS 支持**: 主要支持 Linux 和 macOS，Windows 支持有限
2. **架构支持**: 优先 x86_64 和 arm64，其他架构需验证
3. **网络要求**: 首次安装需要互联网连接
4. **GPU 检测**: 仅支持 NVIDIA (nvidia-smi) 和 Apple Metal

### 6.3 改进建议

#### 短期（1-2 周）
1. **增加离线模式**: 支持从本地缓存安装
   ```bash
   ./install.sh --offline --cache-dir /path/to/cache
   ```

2. **增加进度条**: 长时间操作显示进度
   ```bash
   curl --progress-bar ...
   ```

3. **增加恢复机制**: 失败后可从断点恢复

#### 中期（1-2 月）
1. **容器化安装**: 提供安装器容器镜像
   ```bash
   docker run -v $(pwd):/workspace ruvnet/wifi-densepose-installer
   ```

2. **GUI 安装器**: Tauri/Electron 图形界面

3. **多版本管理**: 支持多版本 Rust/Python 切换

#### 长期（3-6 月）
1. **包管理器分发**: 发布到 Homebrew、APT、YUM
   ```bash
   brew install wifi-densepose
   ```

2. **Nix Flake**: 声明式、可复现的安装
   ```bash
   nix run github:ruvnet/wifi-densepose
   ```

3. **Web 安装器**: 浏览器内一键安装

### 6.4 代码质量建议

```bash
# 当前: 全局变量管理
# 建议: 使用关联数组/结构化数据
declare -A DETECTION_RESULTS=(
    [python]=false
    [rust]=false
    [docker]=false
)

# 当前: 硬编码路径
# 建议: 可配置化
RUST_DIR="${RUST_DIR:-${SCRIPT_DIR}/rust-port/wifi-densepose-rs}"

# 当前: 简单错误处理
# 建议: 增加错误码和详细日志
exit_with_error() {
    local code="$1"
    local message="$2"
    log_error "[$code] $message"
    exit "$code"
}
```

---

## 七、相关文档链接

- [Rust 安装指南](https://www.rust-lang.org/tools/install)
- [ESP-IDF 入门](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/)
- [wasm-pack 文档](https://rustwasm.github.io/wasm-pack/)
- [WiFi-DensePose 构建指南](docs/build-guide.md)
- [架构决策记录](docs/adr/)
