# QEMU ESP32-S3 Installer 研究文档

## 场景与职责

`install-qemu.sh` 是 ADR-061 (QEMU ESP32-S3 Emulation for Firmware Testing) 的配套安装脚本，用于自动化安装 Espressif 的 QEMU 分支（支持 ESP32-S3）。该脚本处理依赖安装、源码编译、PATH 配置和验证测试的完整流程。

**核心职责：**
1. 检测操作系统和发行版
2. 安装系统构建依赖
3. 克隆和编译 Espressif QEMU 分支
4. 创建 PATH 符号链接
5. 验证安装并输出使用说明
6. 支持卸载和检查模式

**适用场景：**
- 新开发者环境搭建
- CI/CD 环境准备
- QEMU 版本升级
- 多平台开发支持

---

## 功能点目的

### 1. 操作系统支持

| 操作系统 | 发行版 | 包管理器 | 状态 |
|----------|--------|----------|------|
| Linux | Ubuntu/Debian | apt | 完全支持 |
| Linux | Fedora/RHEL/CentOS | dnf | 完全支持 |
| Linux | Arch/Manjaro | pacman | 完全支持 |
| Linux | openSUSE | zypper | 完全支持 |
| macOS | - | Homebrew | 完全支持 |
| Windows | WSL | apt | 支持 |
| Windows | Native MINGW | - | **不支持** |

### 2. 依赖安装

| 依赖 | 用途 | 所有平台 |
|------|------|----------|
| git | 源码克隆 | 是 |
| gcc/g++ | 编译器 | 是 |
| python3 | 构建脚本 | 是 |
| ninja | 构建系统 | 是 |
| pkg-config | 库检测 | 是 |
| glib2 | QEMU 依赖 | 是 |
| pixman | 图形支持 | 是 |
| libslirp | 用户模式网络 | 是 |
| libgcrypt | 加密支持 | 是 |

### 3. QEMU 编译配置

```bash
./configure \
    --target-list=xtensa-softmmu \    # 仅 Xtensa 架构
    --enable-slirp \                   # 用户模式网络
    --enable-gcrypt \                  # 加密支持
    --prefix="$INSTALL_DIR/dist"       # 安装前缀
```

### 4. 操作模式

| 模式 | 触发 | 行为 |
|------|------|------|
| 安装 | 默认 | 完整安装流程 |
| 检查 | `--check` | 验证现有安装 |
| 卸载 | `--uninstall` | 删除安装 |
| 帮助 | `-h, --help` | 显示使用说明 |

---

## 具体技术实现

### 操作系统检测

```bash
detect_os() {
    case "$(uname -s)" in
        Linux)
            OS="linux"
            if grep -qi microsoft /proc/version; then
                IS_WSL=true
            fi
            # 从 /etc/os-release 检测发行版
            . /etc/os-release
            case "$ID" in
                ubuntu|debian|pop) DISTRO="debian" ;;
                fedora|rhel|centos) DISTRO="fedora" ;;
                arch|manjaro) DISTRO="arch" ;;
                opensuse*) DISTRO="suse" ;;
            esac
            ;;
        Darwin) OS="macos"; DISTRO="macos" ;;
        MINGW*|MSYS*) # 不支持，退出
    esac
}
```

### 依赖安装（按发行版）

**Debian/Ubuntu:**
```bash
sudo apt-get install -y \
    git build-essential python3 python3-pip python3-venv \
    ninja-build pkg-config libglib2.0-dev libpixman-1-dev \
    libslirp-dev libgcrypt-dev
```

**Fedora/RHEL:**
```bash
sudo dnf install -y \
    git gcc gcc-c++ make python3 python3-pip \
    ninja-build pkgconfig glib2-devel pixman-devel \
    libslirp-devel libgcrypt-devel
```

**macOS:**
```bash
brew install glib pixman ninja pkg-config libslirp libgcrypt
```

### QEMU 源码管理

```bash
SRC_DIR="$INSTALL_DIR"  # 默认 ~/.espressif/qemu

if [ -d "$SRC_DIR/.git" ]; then
    # 已存在，更新到最新
    git -C "$SRC_DIR" fetch origin "$BRANCH" --depth=1
    git -C "$SRC_DIR" checkout "$BRANCH"
else
    # 新克隆
    git clone --depth=1 --branch "$BRANCH" \
        "https://github.com/espressif/qemu.git" "$SRC_DIR"
fi
```

### PATH 配置

```bash
LOCAL_BIN="$HOME/.local/bin"
mkdir -p "$LOCAL_BIN"

# 创建符号链接
ln -sf "$BUILD_DIR/qemu-system-xtensa" \
    "$LOCAL_BIN/qemu-system-xtensa"

# 检查 PATH
if ! echo "$PATH" | tr ':' '\n' | grep -qx "$LOCAL_BIN"; then
    warn "$LOCAL_BIN is not in your PATH"
    warn "Add this to your shell profile:"
    echo "  export PATH=\"\$HOME/.local/bin:\$PATH\""
fi
```

### Python 包安装

```bash
pip3 install --user --quiet \
    esptool \                    # ESP32 工具
    pyyaml \                     # YAML 解析
    esp-idf-nvs-partition-gen    # NVS 分区生成
```

---

## 关键代码路径与文件引用

### 核心函数

| 函数 | 行号 | 职责 |
|------|------|------|
| `info()`, `ok()`, `warn()`, `err()` | 10-14 | 彩色日志输出 |
| `usage()` | 26-54 | 帮助信息 |
| `detect_os()` | 71-108 | 操作系统检测 |
| `check_installation()` | 111-131 | 验证现有安装 |
| `install_deps()` | 173-220 | 安装系统依赖 |
| `main install flow` | 158-337 | 主安装流程 |

### 配置变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `INSTALL_DIR` | `$HOME/.espressif/qemu` | 安装目录 |
| `BRANCH` | `esp-develop` | QEMU 分支 |
| `JOBS` | `nproc` | 并行编译任务数 |
| `QEMU_REPO` | `espressif/qemu.git` | 源码仓库 |

### 退出码

| 码 | 含义 |
|----|------|
| 0 | 成功 |
| 1 | 依赖安装失败 |
| 2 | 编译失败 |
| 3 | 不支持的操作系统 |

### 依赖文件

| 文件 | 路径 | 关系 |
|------|------|------|
| ADR-061 | `docs/adr/ADR-061-qemu-esp32s3-firmware-testing.md` | 测试规范 |
| QEMU 测试 | `scripts/qemu-esp32s3-test.sh` | 下游使用 |
| 固件 | `firmware/esp32-csi-node/` | 测试目标 |

---

## 依赖与外部交互

### 外部依赖

| 类别 | 工具 | 必需 |
|------|------|------|
| 构建 | git, gcc, g++, make | 是 |
| 构建 | ninja, pkg-config | 是 |
| 库 | glib2, pixman | 是 |
| 网络 | libslirp | 是 |
| 加密 | libgcrypt | 是 |
| Python | python3, pip | 是 |
| 特权 | sudo | 条件 |

### 外部系统交互

```
┌─────────────────┐     git clone      ┌─────────────────┐
│  install-qemu   │ ─────────────────> │  Espressif      │
│     (bash)      │                    │  QEMU Repo      │
└─────────────────┘                    └─────────────────┘
        │
        │ ./configure && make
        ▼
┌─────────────────┐
│  QEMU Binary    │
│  (xtensa-softmmu)│
└─────────────────┘
        │
        │ ln -s
        ▼
┌─────────────────┐
│ ~/.local/bin/   │
│ qemu-system-xtensa
└─────────────────┘
```

### 网络访问

| 目标 | 用途 | 离线替代 |
|------|------|----------|
| github.com/espressif/qemu | 源码克隆 | 本地镜像 |
| pypi.org | Python 包 | 本地索引 |

---

## 风险、边界与改进建议

### 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 依赖安装失败 | 无法编译 | 清晰的错误提示和退出码 |
| 编译内存不足 | 构建失败 | 建议使用 `--jobs` 限制并行度 |
| 网络不可达 | 无法克隆 | 支持本地源码目录 |
| 权限不足 | 无法安装依赖 | 使用 sudo 提示 |
| WSL 兼容性问题 | 运行时错误 | 检测并警告 |

### 边界条件

1. **磁盘空间**：完整构建需要约 2-3 GB 磁盘空间
2. **内存需求**：并行编译建议至少 4 GB RAM
3. **编译时间**：首次编译可能需要 10-30 分钟
4. **Python 版本**：需要 Python 3.7+

### 改进建议

1. **可靠性增强**
   - 添加磁盘空间检查
   - 实现构建进度显示
   - 添加网络连通性检查
   - 支持断点续传克隆

2. **功能扩展**
   - 支持多版本 QEMU 并存
   - 添加更新检查功能
   - 支持预编译二进制下载
   - 集成 ccache 加速重建

3. **用户体验**
   - 添加交互式配置向导
   - 提供一键安装脚本
   - 添加图形界面选项
   - 生成 IDE 配置文件

4. **CI/CD 集成**
   - 提供 GitHub Actions 模板
   - 支持 Docker 镜像构建
   - 添加版本锁定文件支持
   - 实现无人值守安装

5. **安全加固**
   - 验证源码签名
   - 检查依赖项 CVE
   - 支持最小权限安装
   - 添加安装审计日志

6. **平台扩展**
   - 支持 ARM64 主机
   - 添加 FreeBSD 支持
   - 支持 NixOS
   - 集成到包管理器
