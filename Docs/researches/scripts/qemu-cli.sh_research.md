# qemu-cli.sh 深度研究文档

## 文件信息
- **路径**: `scripts/qemu-cli.sh`
- **大小**: 12,851 bytes
- **类型**: Bash CLI 工具
- **关联 ADR**: ADR-061 (QEMU Testing Framework)

---

## 一、场景与职责

### 1.1 应用场景
`qemu-cli.sh` 是 **QEMU ESP32-S3 测试的统一命令行入口**，提供单一命令接口来执行所有 QEMU 相关测试操作。这是 ADR-061 测试框架的用户交互层。

**核心应用场景包括：**
- **开发测试**: 快速运行单节点或多节点测试
- **CI/CD 集成**: 统一的测试命令接口
- **环境管理**: 检查和管理 QEMU 安装状态
- **Swarm 测试**: 运行复杂的集群配置测试
- **混沌测试**: 执行故障注入测试

### 1.2 系统职责
1. **命令分发**: 将用户命令路由到相应的测试脚本
2. **环境检测**: 自动检测 QEMU、ESP-IDF、Rust 等工具链
3. **参数传递**: 正确处理并传递参数给底层脚本
4. **状态展示**: 显示安装状态和版本信息

---

## 二、功能点目的

### 2.1 核心功能模块

| 命令 | 目的 | 底层脚本 |
|-----|------|---------|
| `install` | 安装 QEMU ESP32-S3 支持 | `install-qemu.sh` |
| `test` | 运行单节点固件测试 | `qemu-esp32s3-test.sh` |
| `mesh` | 运行多节点网格测试 | `qemu-mesh-test.sh` |
| `swarm` | 运行 Swarm 配置器 | `qemu_swarm.py` |
| `snapshot` | 运行快照测试 | `qemu-snapshot-test.sh` |
| `chaos` | 运行混沌/故障注入测试 | `qemu-chaos-test.sh` |
| `fuzz` | 运行模糊测试 | `make -C test fuzz` |
| `nvs` | 生成 NVS 测试矩阵 | `generate_nvs_matrix.py` |
| `health` | 检查固件健康状态 | `check_health.py` |
| `status` | 显示安装状态 | 内联实现 |

### 2.2 命令分类

```
qemu-cli.sh
├── 安装管理
│   └── install - QEMU 安装
├── 测试执行
│   ├── test - 单节点测试
│   ├── mesh - 多节点网格
│   ├── swarm - Swarm 测试
│   ├── snapshot - 快照测试
│   └── chaos - 混沌测试
├── 工具
│   ├── fuzz - 模糊测试
│   ├── nvs - NVS 矩阵生成
│   └── health - 健康检查
└── 信息
    └── status - 状态显示
```

---

## 三、具体技术实现

### 3.1 命令分发机制

```bash
main() {
    local cmd="${1:-help}"
    shift 2>/dev/null || true

    case "$cmd" in
        install)        cmd_install "$@" ;;
        test)           cmd_test "$@" ;;
        mesh)           cmd_mesh "$@" ;;
        swarm)          cmd_swarm "$@" ;;
        snapshot)       cmd_snapshot "$@" ;;
        chaos)          cmd_chaos "$@" ;;
        fuzz)           cmd_fuzz "$@" ;;
        nvs)            cmd_nvs "$@" ;;
        health)         cmd_health "$@" ;;
        status)         cmd_status "$@" ;;
        help|-h|--help) cmd_help ;;
        --version)      echo "qemu-cli.sh v${VERSION}" ;;
        --completions)  print_completions ;;
        *)              err "Unknown command: $cmd"; exit 1 ;;
    esac
}
```

### 3.2 QEMU 自动检测

```bash
detect_qemu() {
    # 1. 显式环境变量
    if [[ -n "${QEMU_PATH:-}" ]] && [[ -x "$QEMU_PATH" ]]; then
        echo "$QEMU_PATH"; return 0
    fi
    
    # 2. PATH 中的可执行文件
    local qemu
    qemu="$(command -v qemu-system-xtensa 2>/dev/null || true)"
    if [[ -n "$qemu" ]]; then echo "$qemu"; return 0; fi
    
    # 3. Espressif 默认构建位置
    local espressif_qemu="$HOME/.espressif/qemu/build/qemu-system-xtensa"
    if [[ -x "$espressif_qemu" ]]; then echo "$espressif_qemu"; return 0; fi
    
    return 1
}
```

### 3.3 命令实现示例

#### 3.3.1 单节点测试
```bash
cmd_test() {
    if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then
        echo "Usage: qemu-cli.sh test [--timeout N] [extra args...]"
        return 0
    fi
    need_qemu  # 检查 QEMU 可用性
    info "Running single-node firmware test ..."
    bash "$SCRIPT_DIR/qemu-esp32s3-test.sh" "$@"
}
```

#### 3.3.2 多节点网格测试
```bash
cmd_mesh() {
    if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then
        echo "Usage: qemu-cli.sh mesh [N] [extra args...]"
        return 0
    fi
    need_qemu
    local nodes="${1:-3}"
    shift 2>/dev/null || true
    info "Running ${nodes}-node mesh test ..."
    bash "$SCRIPT_DIR/qemu-mesh-test.sh" "$nodes" "$@"
}
```

#### 3.3.3 Swarm 测试
```bash
cmd_swarm() {
    if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then
        echo "Usage: qemu-cli.sh swarm [--preset NAME] [--list-presets] [args...]"
        return 0
    fi
    need_qemu
    local py; py="$(detect_python)"
    info "Running swarm configurator ..."
    "$py" "$SCRIPT_DIR/qemu_swarm.py" "$@"
}
```

#### 3.3.4 模糊测试
```bash
cmd_fuzz() {
    local duration="${FUZZ_DURATION:-30}"
    if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then
        echo "Usage: qemu-cli.sh fuzz [--duration N]"
        return 0
    fi
    while [[ $# -gt 0 ]]; do
        case "$1" in
            --duration) duration="$2"; shift 2 ;;
            *) warn "Unknown fuzz option: $1"; shift ;;
        esac
    done
    if ! command -v clang >/dev/null 2>&1; then
        die "clang not found. Fuzz targets require clang with libFuzzer."
    fi
    info "Building and running fuzz targets (${duration}s each) ..."
    make -C "$FUZZ_DIR" run_all FUZZ_DURATION="$duration"
}
```

### 3.4 状态检查实现

```bash
cmd_status() {
    set +e  # 禁用 errexit，确保显示所有状态
    
    # QEMU 状态
    local qemu_bin
    qemu_bin="$(detect_qemu 2>/dev/null)"
    if [[ -n "$qemu_bin" ]]; then
        ok "QEMU: installed ($qemu_ver)"
    else
        warn "QEMU: not found"
    fi
    
    # ESP-IDF 状态
    if [[ -n "${IDF_PATH:-}" ]] && [[ -d "$IDF_PATH" ]]; then
        ok "ESP-IDF: available"
    else
        warn "ESP-IDF: IDF_PATH not set"
    fi
    
    # Python 状态
    local py; py="$(detect_python)"
    if command -v "$py" >/dev/null 2>&1; then
        ok "Python: $py_version"
    else
        warn "Python: not found"
    fi
    
    # Clang 状态 (用于 fuzz)
    if command -v clang >/dev/null 2>&1; then
        ok "Clang: $clang_version"
    else
        warn "Clang: not found (needed for fuzz)"
    fi
    
    # 固件构建状态
    if [[ -f "$fw_bin" ]]; then
        ok "Firmware: built ($fw_size bytes)"
    else
        warn "Firmware: not built"
    fi
}
```

### 3.5 Tab 补全支持

```bash
print_completions() {
    cat <<'COMP'
_qemu_cli_completions() {
    local cmds="install test mesh swarm snapshot chaos fuzz nvs health status help"
    local cur="${COMP_WORDS[COMP_CWORD]}"
    if [[ $COMP_CWORD -eq 1 ]]; then
        COMPREPLY=( $(compgen -W "$cmds" -- "$cur") )
    fi
}
complete -F _qemu_cli_completions qemu-cli.sh
COMP
}
```

---

## 四、关键代码路径与文件引用

### 4.1 代码结构

```
qemu-cli.sh
├── 颜色定义 (RED, GREEN, etc.)
├── 路径解析 (SCRIPT_DIR, PROJECT_ROOT, etc.)
├── Helper 函数
│   ├── info(), ok(), warn(), err(), die()
│   ├── need_qemu()
│   ├── detect_qemu()
│   └── detect_python()
├── 命令实现
│   ├── cmd_help()
│   ├── cmd_install()
│   ├── cmd_test()
│   ├── cmd_mesh()
│   ├── cmd_swarm()
│   ├── cmd_snapshot()
│   ├── cmd_chaos()
│   ├── cmd_fuzz()
│   ├── cmd_nvs()
│   ├── cmd_health()
│   └── cmd_status()
├── 补全输出 (print_completions)
└── 主分发 (main)
```

### 4.2 外部依赖

| 依赖 | 用途 | 检测方式 |
|-----|------|---------|
| `qemu-system-xtensa` | ESP32-S3 模拟 | `detect_qemu()` |
| `python3` | Python 脚本执行 | `detect_python()` |
| `clang` | 模糊测试编译 | `command -v clang` |
| `cargo` | Rust 构建 | `command -v cargo` |

### 4.3 相关文件

| 文件 | 关系 | 说明 |
|-----|------|------|
| `scripts/install-qemu.sh` | 被调用 | QEMU 安装脚本 |
| `scripts/qemu-esp32s3-test.sh` | 被调用 | 单节点测试 |
| `scripts/qemu-mesh-test.sh` | 被调用 | 多节点网格测试 |
| `scripts/qemu_swarm.py` | 被调用 | Swarm 配置器 |
| `scripts/qemu-snapshot-test.sh` | 被调用 | 快照测试 |
| `scripts/qemu-chaos-test.sh` | 被调用 | 混沌测试 |
| `scripts/generate_nvs_matrix.py` | 被调用 | NVS 矩阵生成 |
| `scripts/check_health.py` | 被调用 | 健康检查 |
| `firmware/esp32-csi-node/test/` | 模糊测试目录 | libFuzzer 目标 |

---

## 五、依赖与外部交互

### 5.1 命令行接口

```bash
# 显示帮助
qemu-cli.sh help

# 安装 QEMU
qemu-cli.sh install

# 运行单节点测试
qemu-cli.sh test
qemu-cli.sh test --timeout 120

# 运行多节点网格测试 (默认 3 节点)
qemu-cli.sh mesh
qemu-cli.sh mesh 5

# 运行 Swarm 测试
qemu-cli.sh swarm --preset smoke
qemu-cli.sh swarm --preset standard
qemu-cli.sh swarm --list-presets

# 运行混沌测试
qemu-cli.sh chaos

# 运行模糊测试
qemu-cli.sh fuzz --duration 60

# 生成 NVS 矩阵
qemu-cli.sh nvs --list

# 健康检查
qemu-cli.sh health build/qemu_output.log

# 显示状态
qemu-cli.sh status

# 启用 Tab 补全
eval "$(qemu-cli.sh --completions)"
```

### 5.2 环境变量

| 变量 | 默认值 | 说明 |
|-----|-------|------|
| `QEMU_PATH` | 自动检测 | QEMU 二进制路径 |
| `FUZZ_DURATION` | 30 | 模糊测试持续时间（秒） |
| `FUZZ_JOBS` | 1 | 并行模糊测试作业数 |
| `IDF_PATH` | - | ESP-IDF 安装路径 |

### 5.3 调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│                      qemu-cli.sh                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐                                            │
│  │   main()    │                                            │
│  └──────┬──────┘                                            │
│         │                                                   │
│    ┌────┴────┬────────┬────────┬────────┬────────┐         │
│    ▼         ▼        ▼        ▼        ▼        ▼         │
│ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐     │
│ │install│ │ test │ │ mesh │ │swarm │ │ chaos│ │ fuzz │     │
│ └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘     │
│    │        │        │        │        │        │          │
│    ▼        ▼        ▼        ▼        ▼        ▼          │
│ ┌─────────────────────────────────────────────────────┐   │
│ │              底层脚本调用                             │   │
│ │  install-qemu.sh                                    │   │
│ │  qemu-esp32s3-test.sh                               │   │
│ │  qemu-mesh-test.sh                                  │   │
│ │  qemu_swarm.py                                      │   │
│ │  qemu-chaos-test.sh                                 │   │
│ │  make -C test fuzz                                  │   │
│ └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 命令路由风险
| 风险 | 描述 | 影响 |
|-----|------|------|
| **参数传递** | 复杂参数可能传递错误 | 底层脚本接收错误参数 |
| **路径变化** | 脚本位置改变导致调用失败 | 需要更新 SCRIPT_DIR |
| **循环依赖** | 脚本间可能循环调用 | 需要检查调用链 |

#### 6.1.2 环境检测风险
| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **QEMU 版本** | 不检查 QEMU 版本兼容性 | 在底层脚本中检查 |
| **Python 版本** | 不验证 Python 版本 | 依赖底层脚本检查 |

### 6.2 边界条件

```bash
# 默认节点数
cmd_mesh() {
    local nodes="${1:-3}"  # 默认 3 节点
}

# 模糊测试默认时长
cmd_fuzz() {
    local duration="${FUZZ_DURATION:-30}"  # 默认 30 秒
}

# 帮助参数识别
cmd_*() {
    if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then
        # 显示帮助
    fi
}
```

### 6.3 改进建议

#### 6.3.1 功能增强
1. **配置管理**: 支持 `.qemu-cli.yaml` 配置文件
2. **日志统一**: 统一所有测试的日志格式和位置
3. **并行执行**: 支持多个独立测试并行运行
4. **结果聚合**: 汇总多个测试的结果报告

#### 6.3.2 命令扩展
```bash
# 建议: 测试列表命令
qemu-cli.sh list-tests

# 建议: 测试历史
qemu-cli.sh history

# 建议: 配置验证
qemu-cli.sh validate-config

# 建议: 清理命令
qemu-cli.sh clean
```

#### 6.3.3 用户体验
1. **进度显示**: 长时间运行的测试显示进度
2. **结果高亮**: 彩色输出测试结果
3. **自动补全**: 更智能的 tab 补全
4. **别名支持**: 支持命令别名定义

### 6.4 测试建议

```bash
# 基础命令测试
qemu-cli.sh help
qemu-cli.sh --version
qemu-cli.sh status

# 各命令帮助测试
qemu-cli.sh test --help
qemu-cli.sh mesh --help
qemu-cli.sh swarm --help

# Tab 补全测试
eval "$(qemu-cli.sh --completions)"
complete -p qemu-cli.sh
```

---

## 七、总结

`qemu-cli.sh` 是 RuView 项目中 QEMU 测试框架的统一入口，实现了：

1. **统一接口**: 单一命令访问所有测试功能
2. **环境感知**: 自动检测工具链和依赖
3. **命令路由**: 智能分发到相应的底层脚本
4. **用户体验**: 彩色输出、帮助文档、Tab 补全

该脚本作为 ADR-061 测试框架的 CLI 层，简化了开发者和 CI/CD 系统与 QEMU 测试套件的交互，是整个测试基础设施的关键组件。
