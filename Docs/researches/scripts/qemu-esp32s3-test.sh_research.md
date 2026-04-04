# qemu-esp32s3-test.sh 深度研究文档

## 文件信息
- **路径**: `scripts/qemu-esp32s3-test.sh`
- **大小**: 7,405 bytes
- **类型**: Bash 测试脚本
- **关联 ADR**: ADR-061 (QEMU Testing Framework)

---

## 一、场景与职责

### 1.1 应用场景
`qemu-esp32s3-test.sh` 是 **QEMU ESP32-S3 单节点固件测试脚本**，用于在模拟环境中验证 ESP32-S3 CSI 节点固件的功能正确性。这是 ADR-061 测试框架的基础测试层。

**核心应用场景包括：**
- **固件功能验证**: 在提交前验证固件基本功能
- **CI/CD 门禁**: 作为持续集成的自动化测试步骤
- **回归测试**: 验证修改是否引入新的问题
- **Mock CSI 测试**: 在无硬件环境下测试 CSI 处理逻辑

### 1.2 系统职责
1. **固件构建**: 使用 idf.py 构建带 Mock CSI 的固件
2. **镜像合并**: 将 bootloader、分区表、固件合并为单个 flash 镜像
3. **NVS 注入**: 可选注入预配置的 NVS 分区
4. **QEMU 执行**: 在 QEMU 中运行固件并捕获 UART 输出
5. **结果验证**: 使用 Python 脚本验证输出内容

---

## 二、功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 实现方式 |
|---------|------|---------|
| **依赖检查** | 验证 QEMU、Python、esptool 可用 | `command -v` |
| **固件构建** | 编译 ESP32-S3 固件 | `idf.py build` |
| **镜像合并** | 创建统一 flash 镜像 | `esptool merge_bin` |
| **NVS 注入** | 注入配置数据 | `dd` 命令 |
| **QEMU 运行** | 执行固件测试 | `qemu-system-xtensa` |
| **输出验证** | 验证 UART 输出 | `validate_qemu_output.py` |

### 2.2 测试流程

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  依赖检查   │ -> │  固件构建   │ -> │  镜像合并   │
└─────────────┘    └─────────────┘    └──────┬──────┘
                                             │
┌─────────────┐    ┌─────────────┐    ┌──────┴──────┐
│  结果验证   │ <- │  QEMU 运行  │ <- │  NVS 注入   │
│ (Python)    │    │ (timeout)   │    │  (可选)     │
└─────────────┘    └─────────────┘    └─────────────┘
```

---

## 三、具体技术实现

### 3.1 固件构建配置

```bash
# 使用 QEMU 专用 sdkconfig 覆盖
idf.py -C "$FIRMWARE_DIR" \
    -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.qemu" \
    build
```

**关键配置差异:**
- `sdkconfig.defaults`: 默认配置
- `sdkconfig.qemu`: QEMU 专用覆盖（启用 Mock CSI 等）

### 3.2 Flash 镜像合并

```bash
# 检查可选的 OTA 数据分区
OTA_DATA_ARGS=""
if [ -f "$BUILD_DIR/ota_data_initial.bin" ]; then
    OTA_DATA_ARGS="0xf000 $BUILD_DIR/ota_data_initial.bin"
fi

# 合并所有分区
python3 -m esptool --chip esp32s3 merge_bin -o "$FLASH_IMAGE" \
    --flash_mode dio --flash_freq 80m --flash_size 8MB \
    0x0     "$BUILD_DIR/bootloader/bootloader.bin" \
    0x8000  "$BUILD_DIR/partition_table/partition-table.bin" \
    $OTA_DATA_ARGS \
    0x20000 "$BUILD_DIR/esp32-csi-node.bin"
```

**分区布局:**
| 偏移 | 内容 | 文件 |
|-----|------|------|
| 0x0 | Bootloader | `bootloader.bin` |
| 0x8000 | 分区表 | `partition-table.bin` |
| 0x9000 | NVS (可选注入) | `nvs_test.bin` |
| 0xf000 | OTA 数据 (可选) | `ota_data_initial.bin` |
| 0x20000 | 应用程序 | `esp32-csi-node.bin` |

### 3.3 NVS 分区注入

```bash
NVS_FILE="${NVS_BIN:-$BUILD_DIR/nvs_test.bin}"
if [ -f "$NVS_FILE" ]; then
    # NVS 分区偏移 = 0x9000 = 36864
    dd if="$NVS_FILE" of="$FLASH_IMAGE" \
        bs=1 seek=$((0x9000)) conv=notrunc 2>/dev/null
fi
```

### 3.4 QEMU 执行

```bash
# 构建 QEMU 参数
QEMU_ARGS=(
    -machine esp32s3
    -nographic
    -drive "file=$FLASH_IMAGE,if=mtd,format=raw"
    -serial mon:stdio
    -no-reboot
)

# 可选启用网络
if [ "${QEMU_NET:-1}" != "0" ]; then
    QEMU_ARGS+=(-nic "user,model=open_eth,net=10.0.2.0/24,host=10.0.2.2")
fi

# 带超时执行
$TIMEOUT_CMD "$TIMEOUT_SEC" "$QEMU_BIN" "${QEMU_ARGS[@]}" 2>&1 | tee "$LOG_FILE"
```

### 3.5 超时处理

```bash
# 跨平台超时命令检测
TIMEOUT_CMD="timeout"
if ! command -v timeout &>/dev/null; then
    if command -v gtimeout &>/dev/null; then
        TIMEOUT_CMD="gtimeout"  # macOS
    else
        echo "WARNING: 'timeout' command not found."
        TIMEOUT_CMD=""
    fi
fi

# 退出码处理
if [ "$QEMU_EXIT" -eq 124 ]; then
    echo "QEMU exited via timeout (expected)"
elif [ "$QEMU_EXIT" -ne 0 ]; then
    echo "WARNING: QEMU exited with code $QEMU_EXIT"
fi
```

---

## 四、关键代码路径与文件引用

### 4.1 代码结构

```
qemu-esp32s3-test.sh
├── Help 函数 (usage)
├── 路径定义
│   ├── FIRMWARE_DIR
│   ├── BUILD_DIR
│   ├── FLASH_IMAGE
│   └── LOG_FILE
├── 前置检查
│   ├── QEMU 检查
│   ├── Python 检查
│   └── esptool 检查
├── 固件构建 (可选)
├── 镜像合并
├── NVS 注入 (可选)
├── QEMU 执行
│   ├── 参数构建
│   ├── 超时处理
│   └── 日志捕获
└── 结果验证
```

### 4.2 外部依赖

| 依赖 | 用途 | 安装方式 |
|-----|------|---------|
| `qemu-system-xtensa` | ESP32-S3 模拟器 | 源码编译 |
| `python3` | esptool 和验证脚本 | 系统内置 |
| `esptool` | Flash 镜像操作 | `pip install esptool` |
| `idf.py` | ESP-IDF 构建系统 | ESP-IDF 安装 |
| `timeout`/`gtimeout` | 执行超时控制 | 系统内置 |

### 4.3 相关文件

| 文件 | 关系 | 说明 |
|-----|------|------|
| `scripts/validate_qemu_output.py` | 调用 | UART 输出验证 |
| `firmware/esp32-csi-node/sdkconfig.qemu` | 配置 | QEMU 专用配置 |
| `firmware/esp32-csi-node/sdkconfig.defaults` | 配置 | 默认配置 |
| `firmware/esp32-csi-node/partitions_4mb.csv` | 配置 | 分区表定义 |
| `build/qemu_flash.bin` | 输出 | 合并后的 flash 镜像 |
| `build/qemu_output.log` | 输出 | UART 日志 |

---

## 五、依赖与外部交互

### 5.1 命令行接口

```bash
# 基础用法
./qemu-esp32s3-test.sh

# 跳过构建 (使用已有固件)
SKIP_BUILD=1 ./qemu-esp32s3-test.sh

# 自定义超时
QEMU_TIMEOUT=120 ./qemu-esp32s3-test.sh

# 指定 QEMU 路径
QEMU_PATH=/opt/qemu/bin/qemu-system-xtensa ./qemu-esp32s3-test.sh

# 禁用网络
QEMU_NET=0 ./qemu-esp32s3-test.sh

# 注入自定义 NVS
NVS_BIN=/path/to/nvs.bin ./qemu-esp32s3-test.sh

# 显示帮助
./qemu-esp32s3-test.sh --help
```

### 5.2 环境变量

| 变量 | 默认值 | 说明 |
|-----|-------|------|
| `QEMU_PATH` | `qemu-system-xtensa` | QEMU 二进制路径 |
| `QEMU_TIMEOUT` | 60 | 测试超时（秒） |
| `SKIP_BUILD` | - | 设置非空则跳过构建 |
| `NVS_BIN` | `build/nvs_test.bin` | NVS 分区路径 |
| `QEMU_NET` | 1 | 设置为 0 禁用网络 |

### 5.3 退出码

| 退出码 | 含义 | 来源 |
|-------|------|------|
| 0 | PASS | `validate_qemu_output.py` |
| 1 | WARN | `validate_qemu_output.py` |
| 2 | FAIL | `validate_qemu_output.py` |
| 3 | FATAL | 构建错误或基础设施故障 |

### 5.4 数据流

```
┌─────────────────────────────────────────────────────────────┐
│              qemu-esp32s3-test.sh                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  输入                                                        │
│  ├── firmware/esp32-csi-node/                               │
│  │   ├── sdkconfig.defaults                                 │
│  │   ├── sdkconfig.qemu                                     │
│  │   └── main/ (源代码)                                      │
│  └── (可选) build/nvs_test.bin                              │
│                                                              │
│  处理流程                                                    │
│  1. idf.py build                                            │
│     └── build/esp32-csi-node.bin                            │
│  2. esptool merge_bin                                       │
│     └── build/qemu_flash.bin                                │
│  3. dd (可选 NVS 注入)                                       │
│  4. qemu-system-xtensa                                      │
│     └── build/qemu_output.log                               │
│  5. validate_qemu_output.py                                 │
│     └── 退出码 (0/1/2/3)                                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 构建风险
| 风险 | 描述 | 影响 |
|-----|------|------|
| **IDF_PATH 未设置** | ESP-IDF 环境未配置 | 构建失败 |
| **依赖缺失** | 缺少子模块或工具链 | 构建失败 |
| **配置冲突** | sdkconfig 冲突 | 构建警告或错误 |

#### 6.1.2 运行时风险
| 风险 | 描述 | 缓解措施 |
|-----|------|---------|
| **QEMU 崩溃** | 固件错误导致 QEMU 崩溃 | 检查退出码 |
| **无限循环** | 固件无正常退出 | 超时机制 |
| **日志丢失** | 输出缓冲区问题 | `tee` 双重输出 |

### 6.2 边界条件

```bash
# 超时边界
TIMEOUT_SEC="${QEMU_TIMEOUT:-60}"

# 构建检查
if [ "${SKIP_BUILD:-}" = "1" ] && [ ! -f "$BUILD_DIR/esp32-csi-node.bin" ]; then
    echo "ERROR: SKIP_BUILD=1 but binary not found"
    exit 3
fi

# 网络配置
if [ "${QEMU_NET:-1}" != "0" ]; then
    QEMU_ARGS+=(-nic "user,model=open_eth,net=10.0.2.0/24,host=10.0.2.2")
fi

# 超时退出码处理
timeout returns 124 when the process is killed by timeout
```

### 6.3 改进建议

#### 6.3.1 功能增强
1. **多配置测试**: 支持批量测试多种 sdkconfig 组合
2. **覆盖率收集**: 集成 GCOV/LCOV 代码覆盖率
3. **性能基准**: 记录和对比执行时间
4. **快照对比**: 与已知良好输出对比

#### 6.3.2 工程改进
```bash
# 建议: 配置文件支持
CONFIG_FILE=qemu-test.yaml ./qemu-esp32s3-test.sh

# 建议: 并行测试
PARALLEL=4 ./qemu-esp32s3-test.sh

# 建议: 增量构建
INCREMENTAL=1 ./qemu-esp32s3-test.sh
```

#### 6.3.3 调试支持
1. **GDB 调试模式**: 附加 GDB 调试器
2. **详细日志**: 增加调试输出级别
3. **Core dump**: 捕获崩溃时的状态
4. **交互模式**: 允许手动交互测试

### 6.4 测试建议

```bash
# 基础功能测试
./qemu-esp32s3-test.sh

# 跳过构建测试
SKIP_BUILD=1 ./qemu-esp32s3-test.sh

# 长超时测试
QEMU_TIMEOUT=120 ./qemu-esp32s3-test.sh

# 无网络测试
QEMU_NET=0 ./qemu-esp32s3-test.sh

# 自定义 NVS 测试
NVS_BIN=/path/to/custom.nvs ./qemu-esp32s3-test.sh
```

---

## 七、调用关系图

```
┌─────────────────────────────────────────────────────────────┐
│              qemu-esp32s3-test.sh                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              前置检查                                 │   │
│  │  - qemu-system-xtensa                               │   │
│  │  - python3                                          │   │
│  │  - esptool                                          │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│              ┌────────────┴────────────┐                   │
│              ▼                         ▼                   │
│  ┌─────────────────────┐   ┌─────────────────────┐         │
│  │   SKIP_BUILD=1      │   │   SKIP_BUILD≠1      │         │
│  │   (使用已有固件)     │   │   (执行构建)        │         │
│  └──────────┬──────────┘   └──────────┬──────────┘         │
│             │                         │                     │
│             └────────────┬────────────┘                     │
│                          ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              镜像合并 (esptool)                       │   │
│  │  - bootloader @ 0x0                                 │   │
│  │  - partition table @ 0x8000                         │   │
│  │  - app @ 0x20000                                    │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│              ┌────────────┴────────────┐                   │
│              ▼                         ▼                   │
│  ┌─────────────────────┐   ┌─────────────────────┐         │
│  │   NVS_BIN 存在      │   │   NVS_BIN 不存在    │         │
│  │   dd 注入 NVS       │   │   跳过注入          │         │
│  │   @ 0x9000          │   │                     │         │
│  └──────────┬──────────┘   └──────────┬──────────┘         │
│             │                         │                     │
│             └────────────┬────────────┘                     │
│                          ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              QEMU 执行                                │   │
│  │  -machine esp32s3                                   │   │
│  │  -serial mon:stdio                                  │   │
│  │  -drive file=qemu_flash.bin                         │   │
│  │  -nic user (可选)                                   │   │
│  │  -timeout 60s                                       │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              结果验证                                 │   │
│  │              validate_qemu_output.py                  │   │
│  │  - 16 项检查                                         │   │
│  │  - 退出码 0/1/2/3                                   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 八、总结

`qemu-esp32s3-test.sh` 是 RuView 项目中 QEMU 测试框架的基础组件，实现了：

1. **端到端测试**: 从源码构建到结果验证的完整流程
2. **灵活配置**: 支持跳过构建、自定义超时、NVS 注入等
3. **跨平台**: 兼容 Linux 和 macOS 的 timeout 命令
4. **标准化输出**: 统一的退出码便于 CI/CD 集成

该脚本是 `qemu-cli.sh` 的底层实现之一，也是多节点测试 (`qemu-mesh-test.sh`) 和混沌测试 (`qemu-chaos-test.sh`) 的基础。
