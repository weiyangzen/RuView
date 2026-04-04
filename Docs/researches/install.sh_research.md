# install.sh 深度研究文档

## 1. 场景与职责

### 1.1 定位与目标
`install.sh` 是 WiFi-DensePose 项目的 **交互式安装编排脚本**，负责检测系统硬件环境、自动推荐安装配置、安装依赖并构建项目。它是用户首次接触项目的核心入口，提供了从"零"到"可用"的完整引导流程。

### 1.2 使用场景
- **首次安装**: 新用户下载项目后的初始化安装
- **环境检查**: 仅检查硬件和软件环境 (`--check-only`)
- **CI/CD 集成**: 非交互式自动化安装 (`--profile <name> --yes`)
- **多平台开发**: 支持 Linux/macOS 的跨平台安装
- **特定场景部署**: 支持多种预定义安装配置 (profile)

### 1.3 核心职责
1. **硬件检测**: 自动检测 GPU、WiFi 网卡、USB 设备等硬件
2. **工具链检测**: 检测 Python、Rust、Docker、Node.js 等开发工具
3. **智能推荐**: 基于检测结果推荐最适合的安装配置
4. **依赖安装**: 自动安装系统依赖和项目依赖
5. **项目构建**: 执行构建流程生成可运行产物
6. **安装报告**: 生成详细的安装后指引

---

## 2. 功能点目的

### 2.1 安装配置 (Profile) 体系

| Profile | 用途 | 大小 | 依赖要求 |
|---------|------|------|---------|
| `verify` | 仅验证 (numpy + scipy) | ~5 MB | Python 3 |
| `python` | 完整 Python 流水线 | ~500 MB | Python 3 + 全量依赖 |
| `rust` | Rust 高性能流水线 | ~200 MB | Rust 工具链 |
| `browser` | WASM 浏览器部署 | ~10 MB | Rust + wasm-pack |
| `iot` | ESP32 传感器网络 | ~0.7 MB | ESP-IDF |
| `docker` | Docker 容器部署 | ~1 GB | Docker |
| `field` | WiFi-Mat 灾害响应套件 | ~62 MB | Rust + WASM |
| `full` | 全部安装 | 可变 | 所有依赖 |

### 2.2 七步安装流程

```
┌─────────────────────────────────────────────────────────────────┐
│  Step 1: System Detection      - 操作系统、架构、RAM、磁盘检测   │
│  Step 2: Toolchain Detection   - 开发工具链检测                 │
│  Step 3: WiFi Hardware Detection - WiFi 硬件和 CSI 能力检测      │
│  Step 4: Profile Selection     - 智能推荐和用户选择             │
│  Step 5: Installing Dependencies - 依赖安装                     │
│  Step 6: Building              - 项目构建                       │
│  Step 7: Post-Install Summary  - 安装总结和下一步指引           │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 命令行选项

| 选项 | 说明 |
|------|------|
| `--profile <name>` | 指定安装配置，跳过交互式选择 |
| `--check-only` | 仅运行硬件/环境检查，不安装 |
| `--verbose` | 显示详细输出 |
| `--yes` | 跳过确认提示，用于自动化 |
| `--help` | 显示帮助信息 |

---

## 3. 具体技术实现

### 3.1 系统检测 (`detect_system`)

**检测项实现**:

```bash
# OS 检测
if [[ "$(uname)" == "Darwin" ]]; then
    OS_TYPE="macos"
    OS_RELEASE="$(sw_vers -productVersion 2>/dev/null || echo 'unknown')"
elif [[ "$(uname)" == "Linux" ]]; then
    OS_TYPE="linux"
    OS_RELEASE="$(. /etc/os-release && echo "${PRETTY_NAME}")"
fi

# 架构检测
ARCH="$(uname -m)"

# RAM 检测 (Linux)
TOTAL_RAM_MB=$(awk '/MemTotal/ {print int($2/1024)}' /proc/meminfo 2>/dev/null || echo 0)

# RAM 检测 (macOS)
TOTAL_RAM_MB=$(( $(sysctl -n hw.memsize 2>/dev/null || echo 0) / 1024 / 1024 ))

# 磁盘空间检测
DISK_FREE_MB=$(df -m "${SCRIPT_DIR}" 2>/dev/null | awk 'NR==2 {print $4}' || echo 0)

# GPU 检测 (NVIDIA)
if command -v nvidia-smi &>/dev/null; then
    GPU_INFO="$(nvidia-smi --query-gpu=name --format=csv,noheader 2>/dev/null | head -1 || echo '')"
    HAS_GPU=true
fi

# GPU 检测 (Apple Metal)
if command -v metal &>/dev/null || [ -d "/System/Library/Frameworks/Metal.framework" ]; then
    HAS_GPU=true
    GPU_INFO="Apple Metal"
fi
```

**资源阈值**:
- RAM: 推荐 8192+ MB，最低 4096 MB
- 磁盘: 推荐 5000+ MB，最低 2000 MB

### 3.2 工具链检测 (`detect_toolchains`)

**Python 检测**:
```bash
if command -v python3 &>/dev/null; then
    PYTHON_CMD=python3
    HAS_PYTHON=true
elif command -v python &>/dev/null; then
    # 验证是 Python 3
    PY_VER="$(python --version 2>&1)"
    if [[ "$PY_VER" == *"3."* ]]; then
        PYTHON_CMD=python
        HAS_PYTHON=true
    fi
fi

# Python 包检测
$PYTHON_CMD -c "import numpy" 2>/dev/null && NUMPY_OK=true
$PYTHON_CMD -c "import scipy" 2>/dev/null && SCIPY_OK=true
$PYTHON_CMD -c "import torch" 2>/dev/null && TORCH_OK=true
$PYTHON_CMD -c "import fastapi" 2>/dev/null && FASTAPI_OK=true
```

**Rust 检测**:
```bash
if command -v rustc &>/dev/null; then
    HAS_RUST=true
    RUST_VERSION="$(rustc --version 2>&1)"
fi

if command -v cargo &>/dev/null; then
    HAS_CARGO=true
fi

# WASM 目标检测
if $HAS_RUST && rustup target list --installed 2>/dev/null | grep -q "wasm32-unknown-unknown"; then
    HAS_WASM_TARGET=true
fi

# wasm-pack 检测
if command -v wasm-pack &>/dev/null; then
    HAS_WASM_PACK=true
fi
```

**系统库检测**:
```bash
# pkg-config
if command -v pkg-config &>/dev/null; then
    HAS_PKGCONFIG=true
fi

# GCC
if command -v gcc &>/dev/null || command -v cc &>/dev/null; then
    HAS_GCC=true
fi

# OpenBLAS (多平台检测)
if pkg-config --exists openblas 2>/dev/null || \
   [ -f /usr/lib/libopenblas.so ] || \
   [ -f /usr/lib/x86_64-linux-gnu/libopenblas.so ] || \
   brew list openblas &>/dev/null 2>&1; then
    HAS_OPENBLAS=true
fi
```

### 3.3 WiFi 硬件检测 (`detect_wifi_hardware`)

**Linux WiFi 检测** (多方法降级):

```bash
# 方法 1: /proc/net/wireless
if [ -f /proc/net/wireless ]; then
    ifaces="$(awk 'NR>2 {print $1}' /proc/net/wireless 2>/dev/null | tr -d ':' || true)"
    if [ -n "$ifaces" ]; then
        HAS_WIFI=true
        WIFI_IFACE="$iface"
    fi
fi

# 方法 2: iwconfig
if ! $hw_found && command -v iwconfig &>/dev/null; then
    iface="$(iwconfig 2>/dev/null | grep -o '^\S*' | head -1 || true)"
    if [ -n "$iface" ] && [ "$iface" != "lo" ]; then
        HAS_WIFI=true
        WIFI_IFACE="$iface"
    fi
fi

# 方法 3: ip link
if ! $hw_found && command -v ip &>/dev/null; then
    wireless_ifaces="$(ip link show 2>/dev/null | grep -oP '^\d+: \K(wl\S+)' || true)"
    if [ -n "$wireless_ifaces" ]; then
        HAS_WIFI=true
        WIFI_IFACE="$iface"
    fi
fi

# USB 串口设备检测 (ESP32)
usb_devs="$(ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null || true)"
if [ -n "$usb_devs" ]; then
    ok "USB serial devices detected (possible ESP32)"
fi

# Intel 5300 CSI 工具检测
if [ -d /sys/kernel/debug/ieee80211 ]; then
    for phy in /sys/kernel/debug/ieee80211/*/; do
        if [ -d "${phy}iwlwifi" ]; then
            ok "Intel WiFi debug interface: $(basename "$phy")"
        fi
    done
fi
```

**macOS WiFi 检测**:
```bash
airport="/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport"
if [ -x "$airport" ]; then
    ssid="$($airport -I 2>/dev/null | awk '/ SSID/ {print $2}' || true)"
    if [ -n "$ssid" ]; then
        HAS_WIFI=true
        WIFI_IFACE="en0"
    fi
fi
```

**CSI 能力评估报告**:
```bash
echo -e "  ${BOLD}CSI Capability Assessment:${RESET}"
if $HAS_WIFI; then
    echo -e "  ${GREEN}*${RESET} RSSI-based presence detection: ${GREEN}available${RESET} (commodity WiFi)"
    echo -e "  ${DIM}*${RESET} Full CSI extraction: requires ESP32-S3 mesh or Intel 5300/Atheros NIC"
    echo -e "  ${DIM}*${RESET} DensePose estimation: requires 3+ ESP32 nodes or research-grade NIC"
else
    echo -e "  ${DIM}*${RESET} No WiFi = build/verify only (no live sensing)"
fi
```

### 3.4 智能配置推荐 (`recommend_profile`)

**可用配置检测逻辑**:
```bash
# verify 始终可用
available_profiles+=("verify")

if $HAS_PYTHON; then
    available_profiles+=("python")
fi

if $HAS_RUST && $HAS_CARGO; then
    available_profiles+=("rust")
    if $HAS_WASM_PACK || $HAS_WASM_TARGET; then
        available_profiles+=("browser")
    fi
fi

if $HAS_DOCKER; then
    available_profiles+=("docker")
fi

if $HAS_ESPIDF; then
    available_profiles+=("iot")
fi

if $HAS_RUST && $HAS_CARGO; then
    available_profiles+=("field")
fi
```

**推荐优先级**:
1. 如果 Rust 可用 → 推荐 `rust` (主要运行时)
2. 否则如果 Python 可用 → 推荐 `python`
3. 否则 → 推荐 `verify`

### 3.5 依赖安装 (`install_deps`)

**Profile 分发逻辑**:
```bash
case "$PROFILE" in
    verify)
        install_verify_deps
        ;;
    python)
        install_verify_deps
        install_python_deps
        ;;
    rust)
        install_rust_deps
        ;;
    browser)
        install_rust_deps
        install_wasm_deps
        ;;
    iot)
        install_rust_deps
        install_iot_deps
        ;;
    docker)
        check_docker_deps
        ;;
    field)
        install_rust_deps
        install_field_deps
        ;;
    full)
        install_verify_deps
        install_python_deps
        install_rust_deps
        if $HAS_WASM_PACK || $HAS_WASM_TARGET; then
            install_wasm_deps
        fi
        if $HAS_DOCKER; then
            check_docker_deps
        fi
        ;;
esac
```

**Rust 自动安装**:
```bash
if ! $HAS_RUST; then
    echo "  Rust not found. Installing via rustup..."
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
    source "${HOME}/.cargo/env" 2>/dev/null || true
    HAS_RUST=true
    HAS_CARGO=true
fi
```

**系统库自动安装** (多包管理器支持):
```bash
if [[ "$OS_TYPE" == "linux" ]]; then
    if command -v apt-get &>/dev/null; then
        sudo apt-get update -qq
        sudo apt-get install -y -qq build-essential gfortran libopenblas-dev pkg-config
    elif command -v dnf &>/dev/null; then
        sudo dnf install -y gcc gcc-fortran openblas-devel pkgconf
    fi
elif [[ "$OS_TYPE" == "macos" ]]; then
    if command -v brew &>/dev/null; then
        brew install openblas
    fi
fi
```

### 3.6 项目构建 (`run_build`)

**构建分发逻辑**:
```bash
case "$PROFILE" in
    verify)      build_verify ;;
    python)      build_verify; build_python ;;
    rust)        build_rust ;;
    browser)     build_wasm ;;
    iot)         build_rust_crate "wifi-densepose-hardware" "ESP32 aggregator" ;;
    docker)      build_docker ;;
    field)       build_rust_crate "wifi-densepose-mat" "WiFi-Mat disaster module"; build_wasm_field ;;
    full)        # 组合所有构建
esac
```

**Rust 构建**:
```bash
build_rust() {
    (cd "${RUST_DIR}" && cargo build --release 2>&1 | tail -10)
    
    # 显示构建产物大小
    local target_dir="${RUST_DIR}/target/release"
    for bin in wifi-densepose-cli wifi-densepose-api; do
        if [ -f "${target_dir}/${bin}" ]; then
            local size=$(du -h "${target_dir}/${bin}" 2>/dev/null | cut -f1)
            info "  ${target_dir}/${bin} (${size})"
        fi
    done
    
    # 运行测试
    (cd "${RUST_DIR}" && cargo test --workspace 2>&1 | tail -5)
}
```

**WASM 构建**:
```bash
build_wasm() {
    (cd "${RUST_DIR}" && wasm-pack build crates/wifi-densepose-wasm \
        --target web --release 2>&1 | tail -10)
    
    if [ -d "${RUST_DIR}/crates/wifi-densepose-wasm/pkg" ]; then
        local wasm_size=$(du -sh "${RUST_DIR}/crates/wifi-densepose-wasm/pkg" 2>/dev/null | cut -f1)
        ok "WASM package built (${wasm_size})"
    fi
}

# Field profile 使用 WiFi-Mat 特性
build_wasm_field() {
    (cd "${RUST_DIR}" && wasm-pack build crates/wifi-densepose-wasm \
        --target web --release -- --features mat 2>&1 | tail -10)
}
```

**Docker 构建**:
```bash
build_docker() {
    local target="production"
    if $VERBOSE; then
        target="development"
    fi
    
    (cd "${SCRIPT_DIR}" && docker build --target "${target}" \
        -t wifi-densepose:latest . 2>&1 | tail -10)
}
```

### 3.7 安装后总结 (`post_install`)

**动态生成下一步指引** (根据 profile):

```bash
case "$PROFILE" in
    python)
        echo "    # Start the API server:"
        echo "    uvicorn v1.src.api.main:app --host 0.0.0.0 --port 8000"
        echo ""
        echo "    # Open API docs: http://localhost:8000/docs"
        ;;
    rust)
        echo "    # Run benchmarks:"
        echo "    cd rust-port/wifi-densepose-rs"
        echo "    cargo bench --package wifi-densepose-signal"
        echo ""
        echo "    # Start Rust API server:"
        echo "    cargo run --release --package wifi-densepose-api"
        ;;
    browser)
        echo "    # WASM package is at:"
        echo "    # rust-port/wifi-densepose-rs/crates/wifi-densepose-wasm/pkg/"
        echo ""
        echo "    # Open the 3D visualization:"
        echo "    python3 -m http.server 3000 --directory ui"
        echo "    # Then open: http://localhost:3000/viz.html"
        ;;
esac
```

**RVF 容器大小报告**:
```bash
echo -e "  ${BOLD}RVF Container Sizes:${RESET}"
echo "    IoT (ESP32):        ~0.7 MB  (int4 quantized)"
echo "    Browser (Chrome):   ~10 MB   (int8 quantized)"
echo "    Mobile (WebView):   ~6 MB    (int8 quantized)"
echo "    Field (Disaster):   ~62 MB   (fp16 weights)"
```

---

## 4. 关键代码路径与文件引用

### 4.1 脚本结构

```
install.sh (1080 lines)
├── 头部注释与文档 (行 1-23)
├── set 选项与目录定义 (行 25-28)
├── 颜色定义 (行 30-38)
├── 全局变量 (行 40-66)
├── 辅助函数 (行 68-111)
│   ├── log(), step(), ok(), warn(), fail(), info(), need()
│   ├── banner()
│   └── usage()
├── 参数解析 (行 113-123)
├── 日志初始化 (行 125-126)
│
├── Step 1: System Detection (行 128-198)
│   └── detect_system()
│
├── Step 2: Toolchain Detection (行 200-324)
│   └── detect_toolchains()
│
├── Step 3: WiFi Hardware Detection (行 326-440)
│   └── detect_wifi_hardware()
│
├── Step 4: Profile Selection (行 442-539)
│   └── recommend_profile()
│
├── Step 5: Installing Dependencies (行 541-745)
│   ├── install_deps()
│   ├── install_verify_deps()
│   ├── install_python_deps()
│   ├── install_rust_deps()
│   ├── install_wasm_deps()
│   ├── install_iot_deps()
│   ├── install_field_deps()
│   └── check_docker_deps()
│
├── Step 6: Building (行 747-907)
│   ├── run_build()
│   ├── build_verify()
│   ├── build_python()
│   ├── build_rust()
│   ├── build_rust_crate()
│   ├── build_wasm()
│   ├── build_wasm_field()
│   └── build_docker()
│
├── Step 7: Post-Install Summary (行 909-1040)
│   └── post_install()
│
└── Main Entry (行 1042-1080)
    └── main()
```

### 4.2 外部依赖文件

| 文件路径 | 用途 | 必需 |
|---------|------|------|
| `v1/requirements-lock.txt` | Python 依赖锁定 | 否 (fallback) |
| `requirements.txt` | Python 依赖 | 是 (python profile) |
| `pyproject.toml` | Python 包配置 | 是 (python profile) |
| `example.env` | 环境变量模板 | 否 |
| `.env` | 环境变量 | 否 (自动生成) |
| `rust-port/wifi-densepose-rs/Cargo.toml` | Rust 工作区 | 是 (rust profile) |
| `rust-port/wifi-densepose-rs/crates/` | Rust crate 源码 | 是 (rust profile) |
| `verify` | 验证脚本 | 是 (verify profile) |
| `ui/` | UI 资源 | 否 (browser profile) |
| `firmware/esp32-csi-node/sdkconfig.defaults.example` | ESP32 配置模板 | 否 (iot profile) |

### 4.3 全局变量定义

```bash
# 配置变量
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
RUST_DIR="${SCRIPT_DIR}/rust-port/wifi-densepose-rs"
PROFILE=""
CHECK_ONLY=false
VERBOSE=false
SKIP_CONFIRM=false
INSTALL_LOG="${SCRIPT_DIR}/.install.log"

# 硬件检测结果
HAS_PYTHON=false; PYTHON_CMD=""
HAS_RUST=false; RUST_VERSION=""
HAS_CARGO=false
HAS_WASM_PACK=false
HAS_WASM_TARGET=false
HAS_DOCKER=false; DOCKER_VERSION=""
HAS_NODE=false; NODE_VERSION=""
HAS_NPM=false
HAS_ESPIDF=false
HAS_GIT=false
HAS_GPU=false; GPU_INFO=""
HAS_WIFI=false; WIFI_IFACE=""
HAS_OPENBLAS=false
HAS_PKGCONFIG=false
HAS_GCC=false

# 系统信息
TOTAL_RAM_MB=0
DISK_FREE_MB=0
OS_TYPE=""; OS_RELEASE=""
ARCH=""
```

---

## 5. 依赖与外部交互

### 5.1 外部工具依赖

| 工具 | 用途 | 安装来源 |
|------|------|---------|
| `python3` / `python` | Python 运行时 | 系统包管理器 |
| `rustc` | Rust 编译器 | rustup |
| `cargo` | Rust 包管理 | rustup |
| `wasm-pack` | WASM 构建工具 | cargo install |
| `docker` | 容器运行时 | 系统包管理器 |
| `node` / `npm` | Node.js 运行时 | 系统包管理器 |
| `git` | 版本控制 | 系统包管理器 |
| `idf.py` | ESP-IDF 工具 | 手动安装 |

### 5.2 系统包管理器支持

| 包管理器 | 支持的操作 | 检测方式 |
|---------|-----------|---------|
| `apt-get` | Debian/Ubuntu | `command -v apt-get` |
| `dnf` | Fedora/RHEL | `command -v dnf` |
| `brew` | macOS | `command -v brew` |

### 5.3 网络依赖

| URL | 用途 |
|-----|------|
| `https://sh.rustup.rs` | Rust 安装脚本 |
| PyPI (pip) | Python 包下载 |
| crates.io | Rust crate 下载 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 自动安装系统包需要 sudo
**描述**: `install_rust_deps` 中调用 `sudo apt-get` 或 `sudo dnf`
**影响**: 非 root 用户可能无法自动安装系统依赖
**缓解措施**: 
- 提前检查 sudo 权限
- 提供手动安装指令

#### 风险 2: Rust 安装脚本网络问题
**描述**: `curl | sh` 模式可能因网络问题失败
**影响**: Rust 安装失败导致后续构建失败
**缓解措施**:
- 添加重试逻辑
- 提供离线安装指引

#### 风险 3: 多平台 WiFi 检测不完整
**描述**: Windows 平台 WiFi 检测未实现
**影响**: Windows 用户无法获得 CSI 能力评估
**缓解措施**: 添加 Windows (netsh) 检测支持

#### 风险 4: Profile 选择索引越界
**描述**: 用户输入可能超出有效范围
**缓解措施**: 已处理，无效输入使用默认值

#### 风险 5: 日志文件无限增长
**描述**: `.install.log` 不会被清理
**缓解措施**: 添加日志轮转或大小限制

### 6.2 边界条件

| 边界条件 | 当前行为 | 潜在问题 |
|---------|---------|---------|
| 磁盘空间不足 | 仅警告 | 构建可能中途失败 |
| RAM 不足 | 警告但继续 | 大型构建可能 OOM |
| 网络不可用 | 失败 | 没有离线模式 |
| 部分工具链可用 | 跳过不可用功能 | 用户可能困惑 |
| 重复运行 | 覆盖日志 | 历史记录丢失 |

### 6.3 改进建议

#### 建议 1: 添加配置文件支持
```bash
# install.conf
DEFAULT_PROFILE=rust
SKIP_SYSTEM_DEPS=false
OFFLINE_MODE=false
RUSTUP_MIRROR=https://mirrors.tuna.tsinghua.edu.cn/rustup
```

#### 建议 2: 添加 Windows 支持
```bash
detect_wifi_hardware_windows() {
    # 使用 netsh 检测 WiFi
    local wifi_info=$(netsh wlan show interfaces 2>/dev/null)
    if echo "$wifi_info" | grep -q "State.*connected"; then
        HAS_WIFI=true
        WIFI_IFACE=$(echo "$wifi_info" | grep "Name" | head -1 | awk -F: '{print $2}')
    fi
}
```

#### 建议 3: 添加依赖缓存
```bash
# 缓存已安装的依赖检查
CACHE_FILE="${SCRIPT_DIR}/.install-cache"
if [ -f "$CACHE_FILE" ] && [ "$CACHE_FILE" -nt "$(date -d '1 day ago')" ]; then
    source "$CACHE_FILE"
else
    detect_toolchains
    # 保存检测结果
    declare -p HAS_PYTHON HAS_RUST HAS_CARGO > "$CACHE_FILE"
fi
```

#### 建议 4: 添加并行构建支持
```bash
build_rust_parallel() {
    cd "${RUST_DIR}"
    # 使用 cargo build --jobs 或 make -j
    cargo build --release --workspace --jobs $(nproc)
}
```

#### 建议 5: 添加安装验证
```bash
verify_installation() {
    local errors=0
    
    case "$PROFILE" in
        rust)
            if [ ! -f "${RUST_DIR}/target/release/wifi-densepose-cli" ]; then
                fail "Rust CLI binary not found"
                errors=$((errors + 1))
            fi
            ;;
        python)
            if ! $PYTHON_CMD -c "import wifi_densepose" 2>/dev/null; then
                fail "Python package not installed"
                errors=$((errors + 1))
            fi
            ;;
    esac
    
    return $errors
}
```

#### 建议 6: 添加卸载功能
```bash
uninstall() {
    echo "Removing installed components..."
    
    # Python
    $PYTHON_CMD -m pip uninstall -y wifi-densepose 2>/dev/null || true
    
    # Rust (仅清理构建产物)
    cd "${RUST_DIR}" && cargo clean 2>/dev/null || true
    
    # 清理日志和缓存
    rm -f "${INSTALL_LOG}" "${SCRIPT_DIR}/.install-cache"
    
    ok "Uninstall complete"
}
```

### 6.4 安全建议

1. **Rust 安装脚本校验**: 添加 rustup 安装脚本的 checksum 验证
2. **pip 信任主机**: 使用 `--trusted-host` 时警告用户
3. **sudo 提示**: 在需要 sudo 时明确告知用户即将执行的操作
4. **日志脱敏**: 避免在日志中记录敏感信息 (如密码)

---

## 7. 相关文件索引

### 7.1 调用方
- 用户手动执行
- CI/CD 系统 (GitHub Actions, GitLab CI)
- `Makefile` (通过 `make install` 等目标)

### 7.2 被调用方/依赖
- `verify` - 验证脚本 (verify profile)
- `pyproject.toml` - Python 包配置
- `requirements.txt` - Python 依赖
- `rust-port/wifi-densepose-rs/Cargo.toml` - Rust 工作区
- `example.env` - 环境变量模板

### 7.3 相关脚本
- `Makefile` - 构建编排
- `deploy.sh` - 云部署脚本
- `verify` - 验证脚本

---

*文档生成时间: 2026-04-05*
*研究对象版本: install.sh (37056 bytes)*
