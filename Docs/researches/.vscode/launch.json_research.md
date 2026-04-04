# .vscode/launch.json 研究文档

## 1. 场景与职责

### 1.1 文件定位
`.vscode/launch.json` 是 VS Code 调试配置文件，位于项目根目录的 `.vscode/` 文件夹下。该文件定义了针对 ESP32-S3 CSI Node 固件的 GDB 远程调试配置，是 ADR-061 (QEMU ESP32-S3 Firmware Testing) 架构中的 Layer 4 (GDB Remote Debugging) 的核心组成部分。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **GDB 远程调试配置** | 配置 VS Code 通过 GDB 连接到 QEMU 的 GDB stub (端口 1234) |
| **硬件断点限制设置** | 针对 ESP32-S3 的硬件调试限制（2个硬件断点、2个硬件观察点）进行配置 |
| **调试目标指定** | 指向编译生成的 ELF 文件 (`firmware/esp32-csi-node/build/esp32-csi-node.elf`) |
| **调试器路径配置** | 指定 ESP-IDF 工具链中的 `xtensa-esp-elf-gdb` |

### 1.3 使用场景

1. **固件开发调试**: 开发者在 VS Code 中设置断点，调试 ESP32-S3 固件代码
2. **CI/CD 故障排查**: 当 QEMU 测试失败时，通过 GDB 检查寄存器和内存状态
3. **教学与文档**: 作为 ADR-061 官方文档中推荐的 VS Code 集成方式
4. **硬件在环调试**: 也可用于真实 ESP32-S3 硬件的 JTAG 调试（需调整配置）

---

## 2. 功能点目的

### 2.1 配置项详解

#### 2.1.1 "QEMU ESP32-S3 Debug" (Launch 配置)

```json
{
    "name": "QEMU ESP32-S3 Debug",
    "type": "cppdbg",
    "request": "launch",
    "program": "${workspaceFolder}/firmware/esp32-csi-node/build/esp32-csi-node.elf",
    "cwd": "${workspaceFolder}/firmware/esp32-csi-node",
    "MIMode": "gdb",
    "miDebuggerPath": "xtensa-esp-elf-gdb",
    "miDebuggerServerAddress": "localhost:1234",
    "setupCommands": [...]
}
```

| 字段 | 值 | 目的 |
|------|-----|------|
| `name` | "QEMU ESP32-S3 Debug" | 在 VS Code 调试面板中显示的名称 |
| `type` | "cppdbg" | 使用 Microsoft C/C++ 扩展的调试引擎 |
| `request` | "launch" | 启动调试会话（相对于 "attach"） |
| `program` | `${workspaceFolder}/firmware/esp32-csi-node/build/esp32-csi-node.elf` | 带符号表的固件 ELF 文件路径 |
| `cwd` | `${workspaceFolder}/firmware/esp32-csi-node` | 调试器工作目录 |
| `MIMode` | "gdb" | 使用 GDB 作为底层调试器 |
| `miDebuggerPath` | "xtensa-esp-elf-gdb" | ESP32 Xtensa 架构专用 GDB |
| `miDebuggerServerAddress` | "localhost:1234" | QEMU GDB stub 监听地址 |

#### 2.1.2 "QEMU ESP32-S3 Debug (attach)" (Attach 配置)

与 Launch 配置的区别仅在于 `request: "attach"`，用于附加到已运行的 QEMU 实例。

### 2.2 setupCommands 目的

```json
{
    "description": "Set remote hardware breakpoint limit (ESP32-S3 has 2)",
    "text": "set remote hardware-breakpoint-limit 2",
    "ignoreFailures": false
}
```

| 命令 | 目的 |
|------|------|
| `set remote hardware-breakpoint-limit 2` | ESP32-S3 只有 2 个硬件断点，限制 GDB 使用数量避免溢出 |
| `set remote hardware-watchpoint-limit 2` | ESP32-S3 只有 2 个硬件观察点 |

**技术背景**: ESP32-S3 的 Xtensa LX7 核心有有限的硬件调试资源：
- 2 个硬件断点 (ICOUNT/IBREAK)
- 2 个硬件观察点 (DBREAK)

如果不设置这些限制，GDB 可能尝试设置超过硬件能力的断点，导致调试失败。

---

## 3. 具体技术实现

### 3.1 调试协议栈

```
┌─────────────────────────────────────────────────────────────┐
│                    VS Code UI                               │
│  (Breakpoints, Variables, Call Stack, Watch, Debug Console) │
└───────────────────────┬─────────────────────────────────────┘
                        │ Debug Adapter Protocol (DAP)
┌───────────────────────▼─────────────────────────────────────┐
│              Microsoft C/C++ Extension                      │
│              (implements cppdbg type)                       │
└───────────────────────┬─────────────────────────────────────┘
                        │ GDB/MI (Machine Interface)
┌───────────────────────▼─────────────────────────────────────┐
│              xtensa-esp-elf-gdb                             │
│              (ESP-IDF toolchain GDB)                        │
└───────────────────────┬─────────────────────────────────────┘
                        │ Remote Serial Protocol (RSP)
┌───────────────────────▼─────────────────────────────────────┐
│              QEMU GDB Stub                                  │
│              (listening on :1234)                           │
└───────────────────────┬─────────────────────────────────────┘
                        │ Internal emulation
┌───────────────────────▼─────────────────────────────────────┐
│              QEMU ESP32-S3 Machine                          │
│              (emulating Xtensa LX7 dual-core)               │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 QEMU GDB Stub 启动参数

根据 `scripts/qemu-esp32s3-test.sh` 和 ADR-061 文档，QEMU 需要以下参数启用 GDB stub：

```bash
qemu-system-xtensa \
    -machine esp32s3 \
    -nographic \
    -drive file=build/qemu_flash.bin,if=mtd,format=raw \
    -serial mon:stdio \
    -s -S                    # -s = GDB on :1234, -S = pause at start
```

| 参数 | 含义 |
|------|------|
| `-s` | 等价于 `-gdb tcp::1234`，在 1234 端口启动 GDB stub |
| `-S` | 启动时暂停 CPU，等待 GDB 连接并发送 "continue" |

### 3.3 ELF 文件结构

调试配置的 `program` 字段指向的 ELF 文件包含：

```
$ xtensa-esp-elf-readelf -h firmware/esp32-csi-node/build/esp32-csi-node.elf

ELF Header:
  Magic:   7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF32
  Machine:                           Tensilica Xtensa Processor
  ...
```

该文件由 ESP-IDF 构建系统生成，包含：
- 代码段 (.text)
- 数据段 (.data, .rodata, .bss)
- 调试符号 (.debug_info, .debug_line, .debug_str)
- ESP-IDF 特定的段 (.flash.text, .iram0.text 等)

### 3.4 调试会话流程

1. **启动 QEMU** (带 `-s -S` 参数)
   ```bash
   qemu-system-xtensa -machine esp32s3 -s -S ...
   ```
   QEMU 暂停在复位向量，等待 GDB 连接

2. **VS Code 启动调试** (F5)
   - 读取 `launch.json` 配置
   - 启动 `xtensa-esp-elf-gdb`
   - GDB 发送 `target remote localhost:1234`

3. **GDB 初始化命令序列**
   ```gdb
   (gdb) target remote localhost:1234
   (gdb) set remote hardware-breakpoint-limit 2
   (gdb) set remote hardware-watchpoint-limit 2
   (gdb) # 加载用户设置的断点
   (gdb) continue
   ```

4. **调试交互**
   - 断点命中时，GDB 通知 VS Code
   - VS Code 显示当前行、变量、调用栈
   - 用户可单步执行、查看内存、修改变量

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖文件

| 文件 | 路径 | 关系 |
|------|------|------|
| `launch.json` | `.vscode/launch.json` | 本配置文件 |
| `esp32-csi-node.elf` | `firmware/esp32-csi-node/build/esp32-csi-node.elf` | 调试目标（程序入口） |
| `xtensa-esp-elf-gdb` | ESP-IDF 工具链 | 调试器可执行文件 |

### 4.2 固件源码关键路径

根据 ADR-061 文档，推荐的断点位置：

| 文件 | 函数/位置 | 调试目的 |
|------|-----------|----------|
| `main/main.c` | `app_main()` | 固件入口点 |
| `edge_processing.c` | `edge_task()` | DSP 消费者循环入口 |
| `edge_processing.c` | `process_frame()` | 单帧处理逻辑 |
| `csi_collector.c` | `wifi_csi_callback()` | CSI 帧接收回调 |
| `csi_collector.c` | `csi_serialize_frame()` | ADR-018 序列化 |
| `mock_csi.c` | `mock_timer_cb()` | 模拟 CSI 生成器 |
| `nvs_config.c` | `nvs_config_load()` | NVS 配置加载 |
| `wasm_runtime.c` | `wasm_runtime_on_frame()` | WASM 模块分发 |

### 4.3 构建系统关联

```
firmware/esp32-csi-node/
├── CMakeLists.txt              # 定义项目(esp32-csi-node)
├── sdkconfig.defaults          # 默认 SDK 配置
├── sdkconfig.qemu              # QEMU 覆盖配置（启用 Mock CSI）
├── main/
│   ├── main.c                  # 应用入口
│   ├── edge_processing.c       # DSP 管道
│   ├── csi_collector.c         # CSI 收集
│   ├── mock_csi.c              # 模拟 CSI 生成器
│   └── ...
└── build/
    └── esp32-csi-node.elf      # 调试目标文件（由 idf.py 生成）
```

### 4.4 测试脚本关联

| 脚本 | 功能 | 与 launch.json 的关系 |
|------|------|----------------------|
| `scripts/qemu-esp32s3-test.sh` | 构建并运行 QEMU 测试 | 可添加 `-s -S` 参数启用调试 |
| `scripts/qemu-cli.sh` | 统一 QEMU CLI | 封装了 QEMU 启动逻辑 |
| `scripts/validate_qemu_output.py` | 验证 UART 输出 | 调试时可禁用验证以延长运行时间 |

---

## 5. 依赖与外部交互

### 5.1 外部工具依赖

| 工具 | 用途 | 安装来源 |
|------|------|----------|
| VS Code | IDE 和调试前端 | 官方下载 |
| Microsoft C/C++ Extension | 提供 `cppdbg` 调试类型 | VS Code Marketplace |
| `xtensa-esp-elf-gdb` | ESP32 专用 GDB | ESP-IDF 工具链 |
| QEMU (Espressif fork) | ESP32-S3 模拟器 | `scripts/install-qemu.sh` |

### 5.2 网络端口依赖

| 端口 | 协议 | 用途 |
|------|------|------|
| 1234/tcp | GDB Remote Serial Protocol | GDB 与 QEMU 通信 |

### 5.3 文件系统依赖

```
${workspaceFolder}/
├── .vscode/
│   └── launch.json              # 本配置文件
├── firmware/esp32-csi-node/
│   ├── build/
│   │   └── esp32-csi-node.elf   # 调试目标（构建后生成）
│   └── ...
└── ...
```

### 5.4 与 CI/CD 的交互

`.github/workflows/firmware-qemu.yml` (ADR-061 中定义) 使用 QEMU 进行 CI 测试。当 CI 失败时，开发者可以：

1. 下载 CI 构建的 ELF 文件
2. 使用 `launch.json` 配置在本地调试
3. 复现并修复问题

### 5.5 与文档的关联

| 文档 | 章节 | 内容 |
|------|------|------|
| `docs/adr/ADR-061-qemu-esp32s3-firmware-testing.md` | Layer 4: GDB Remote Debugging | 详细说明 GDB 调试流程 |
| `docs/adr/ADR-061-qemu-esp32s3-firmware-testing.md` | VS Code Integration | 包含 `launch.json` 的完整示例 |
| `firmware/esp32-csi-node/README.md` | 调试章节 | 本地调试指南 |

---

## 6. 风险、边界与改进建议

### 6.1 已知限制与风险

| 风险 | 描述 | 影响等级 |
|------|------|----------|
| **硬件断点限制** | ESP32-S3 仅支持 2 个硬件断点，软件断点需要修改 Flash 内容 | 中 |
| **QEMU 与硬件差异** | QEMU 不完全模拟 ESP32-S3 的所有外设和时序 | 中 |
| **ELF 文件缺失** | 如果未运行 `idf.py build`，ELF 文件不存在，调试会失败 | 高 |
| **端口冲突** | 如果 1234 端口被占用，GDB 连接会失败 | 中 |
| **GDB 版本不匹配** | 使用非 ESP-IDF 的 GDB 可能无法识别 Xtensa 架构 | 高 |
| **路径硬编码** | `program` 路径使用 `${workspaceFolder}`，要求必须从项目根目录打开 VS Code | 低 |

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| QEMU 未启动 | GDB 连接超时，VS Code 显示 "Failed to connect" |
| ELF 与运行固件不匹配 | 断点位置错误，调试信息不准确 |
| 设置超过 2 个断点 | GDB 报错 "Cannot insert breakpoint" |
| 调试时 QEMU 超时退出 | 调试会话异常终止 |
| 多核调试 | ESP32-S3 是双核，但当前配置未显式指定核心，GDB 默认连接主核 (PRO CPU) |

### 6.3 改进建议

#### 6.3.1 配置增强

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "QEMU ESP32-S3 Debug",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/firmware/esp32-csi-node/build/esp32-csi-node.elf",
            "cwd": "${workspaceFolder}/firmware/esp32-csi-node",
            "MIMode": "gdb",
            "miDebuggerPath": "xtensa-esp-elf-gdb",
            "miDebuggerServerAddress": "localhost:1234",
            "setupCommands": [
                {
                    "description": "Set remote hardware breakpoint limit (ESP32-S3 has 2)",
                    "text": "set remote hardware-breakpoint-limit 2",
                    "ignoreFailures": false
                },
                {
                    "description": "Set remote hardware watchpoint limit (ESP32-S3 has 2)",
                    "text": "set remote hardware-watchpoint-limit 2",
                    "ignoreFailures": false
                },
                {
                    "description": "Enable pretty printing",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "Check ELF exists",
            "postDebugTask": "Cleanup"
        },
        {
            "name": "QEMU ESP32-S3 Debug (attach)",
            "type": "cppdbg",
            "request": "attach",
            "program": "${workspaceFolder}/firmware/esp32-csi-node/build/esp32-csi-node.elf",
            "cwd": "${workspaceFolder}/firmware/esp32-csi-node",
            "MIMode": "gdb",
            "miDebuggerPath": "xtensa-esp-elf-gdb",
            "miDebuggerServerAddress": "localhost:1234",
            "setupCommands": [
                {
                    "description": "Set remote hardware breakpoint limit (ESP32-S3 has 2)",
                    "text": "set remote hardware-breakpoint-limit 2",
                    "ignoreFailures": false
                },
                {
                    "description": "Set remote hardware watchpoint limit (ESP32-S3 has 2)",
                    "text": "set remote hardware-watchpoint-limit 2",
                    "ignoreFailures": false
                }
            ]
        },
        {
            "name": "JTAG ESP32-S3 Debug (Hardware)",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/firmware/esp32-csi-node/build/esp32-csi-node.elf",
            "cwd": "${workspaceFolder}/firmware/esp32-csi-node",
            "MIMode": "gdb",
            "miDebuggerPath": "xtensa-esp-elf-gdb",
            "miDebuggerServerAddress": "localhost:3333",
            "setupCommands": [
                {
                    "description": "Set remote hardware breakpoint limit",
                    "text": "set remote hardware-breakpoint-limit 2",
                    "ignoreFailures": false
                },
                {
                    "description": "Set remote hardware watchpoint limit",
                    "text": "set remote hardware-watchpoint-limit 2",
                    "ignoreFailures": false
                },
                {
                    "description": "Reset and halt the target",
                    "text": "mon reset halt",
                    "ignoreFailures": false
                },
                {
                    "description": "Flush register cache",
                    "text": "flushregs",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```

#### 6.3.2 建议添加的任务 (.vscode/tasks.json)

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Check ELF exists",
            "type": "shell",
            "command": "test -f ${workspaceFolder}/firmware/esp32-csi-node/build/esp32-csi-node.elf || (echo 'ELF file not found. Run: idf.py build' && exit 1)",
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "shared"
            }
        },
        {
            "label": "Start QEMU with GDB",
            "type": "shell",
            "command": "bash ${workspaceFolder}/scripts/qemu-esp32s3-test.sh --gdb",
            "isBackground": true,
            "problemMatcher": {
                "pattern": {
                    "regexp": "."
                },
                "background": {
                    "activeOnStart": true,
                    "beginsPattern": ".*",
                    "endsPattern": "QEMU.*GDB.*1234"
                }
            }
        }
    ]
}
```

#### 6.3.3 多核调试支持

ESP32-S3 是双核处理器（PRO CPU 和 APP CPU）。当前配置仅连接主核。如需调试双核：

```json
{
    "setupCommands": [
        {
            "description": "Select CPU 0 (PRO CPU)",
            "text": "set $active_cpu = 0",
            "ignoreFailures": true
        }
    ]
}
```

或使用 OpenOCD 的多核调试配置。

#### 6.3.4 自动化 QEMU 启动

当前配置假设 QEMU 已在外部启动。可以集成自动启动：

```json
{
    "preLaunchTask": "Start QEMU with GDB",
    "miDebuggerServerAddress": "localhost:1234"
}
```

### 6.4 测试验证

验证 `launch.json` 配置正确的步骤：

1. **构建固件**
   ```bash
   cd firmware/esp32-csi-node
   idf.py -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.qemu" build
   ```

2. **启动 QEMU** (带 GDB stub)
   ```bash
   qemu-system-xtensa \
       -machine esp32s3 \
       -nographic \
       -drive file=build/qemu_flash.bin,if=mtd,format=raw \
       -serial mon:stdio \
       -s -S
   ```

3. **在 VS Code 中启动调试** (F5)
   - 选择 "QEMU ESP32-S3 Debug"
   - 设置断点在 `app_main`
   - 验证断点命中

4. **验证硬件断点限制**
   ```gdb
   (gdb) info breakpoints
   # 应显示最多 2 个硬件断点
   ```

---

## 7. 附录

### 7.1 相关 ADR

| ADR | 标题 | 关联内容 |
|-----|------|----------|
| ADR-061 | QEMU ESP32-S3 Firmware Testing | Layer 4: GDB Remote Debugging |
| ADR-018 | ESP32 Dev Implementation | 固件架构 |
| ADR-039 | Edge Intelligence | 调试断点位置 |
| ADR-040 | WASM Programmable Sensing | 调试断点位置 |

### 7.2 参考文档

- [ESP-IDF QEMU Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-guides/tools/qemu.html)
- [Espressif QEMU Fork](https://github.com/espressif/qemu)
- [VS Code C/C++ Debugging](https://code.visualstudio.com/docs/cpp/cpp-debug)
- [GDB Remote Serial Protocol](https://sourceware.org/gdb/onlinedocs/gdb/Remote-Protocol.html)

### 7.3 文件版本信息

| 属性 | 值 |
|------|-----|
| 研究目标 | `.vscode/launch.json` |
| 文件哈希 | (动态生成) |
| 研究日期 | 2026-04-05 |
| 执行器 | kimi (k2p5) |
