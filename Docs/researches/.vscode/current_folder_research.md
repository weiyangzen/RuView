# .vscode 目录研究文档

**研究对象**: `.vscode/launch.json`  
**研究范围**: VS Code 调试配置及其与 QEMU ESP32-S3 固件测试体系的集成  
**执行器**: kimi (k2p5)  
**日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与作用

`.vscode` 目录是 Visual Studio Code 编辑器的配置目录，包含 `launch.json` 文件。该文件定义了 VS Code 的调试启动配置，专门用于 **QEMU ESP32-S3 固件调试**场景。

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| 固件开发调试 | 开发者在 VS Code 中设置断点，调试 ESP32-S3 固件代码 |
| QEMU 仿真测试 | 配合 QEMU 模拟器进行无硬件调试 |
| CI/CD 集成 | 与 GitHub Actions 工作流配合进行自动化测试 |
| 故障排查 | 分析固件崩溃、死锁、内存问题 |

### 1.3 核心职责

1. **GDB 远程调试配置**: 配置 `xtensa-esp-elf-gdb` 作为调试器，连接到 QEMU 的 GDB stub (端口 1234)
2. **硬件断点/观察点限制设置**: ESP32-S3 仅有 2 个硬件断点和 2 个硬件观察点，配置中显式设置以避免超限
3. **调试目标指定**: 指向编译生成的 ELF 文件 (`esp32-csi-node.elf`)

---

## 2. 功能点目的

### 2.1 launch.json 配置详解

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
                }
            ]
        },
        {
            "name": "QEMU ESP32-S3 Debug (attach)",
            "type": "cppdbg",
            "request": "attach",
            ...
        }
    ]
}
```

### 2.2 配置字段解析

| 字段 | 值 | 目的 |
|------|-----|------|
| `type` | `cppdbg` | 使用 VS Code 的 C/C++ 调试扩展 |
| `request` | `launch` / `attach` | 启动新调试会话或附加到已有进程 |
| `program` | `${workspaceFolder}/firmware/esp32-csi-node/build/esp32-csi-node.elf` | 调试符号文件路径 |
| `MIMode` | `gdb` | 使用 GDB 作为底层调试器 |
| `miDebuggerPath` | `xtensa-esp-elf-gdb` | Xtensa 架构专用 GDB |
| `miDebuggerServerAddress` | `localhost:1234` | QEMU GDB stub 监听地址 |
| `setupCommands` | 硬件断点/观察点限制 | 防止超过 ESP32-S3 硬件限制 |

### 2.3 两种调试模式

1. **Launch 模式**: 启动新的调试会话，适用于从头开始调试
2. **Attach 模式**: 附加到已在运行的 QEMU 实例，适用于调试运行中的固件

---

## 3. 具体技术实现

### 3.1 调试架构流程

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   VS Code       │────▶│  xtensa-esp-elf  │────▶│  QEMU GDB stub  │
│   (UI/编辑器)    │◀────│     -gdb         │◀────│   (port 1234)   │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                                        │
                                                        ▼
                                                ┌─────────────────┐
                                                │  ESP32-S3 固件   │
                                                │  (模拟执行)      │
                                                └─────────────────┘
```

### 3.2 QEMU GDB Stub 启动

```bash
# 启动 QEMU 时添加 -s -S 参数
qemu-system-xtensa \
  -machine esp32s3 \
  -nographic \
  -drive file=build/qemu_flash.bin,if=mtd,format=raw \
  -serial mon:stdio \
  -s -S   # -s = GDB on :1234, -S = pause at start
```

### 3.3 关键断点位置（来自 ADR-061）

| 断点位置 | 目的 |
|----------|------|
| `edge_processing.c:dsp_task` | DSP 消费者循环入口 |
| `edge_processing.c:presence_detect` | 阈值比较 |
| `edge_processing.c:fall_detect` | 相位加速度检查 |
| `csi_collector.c:csi_serialize_frame` | ADR-018 序列化 |
| `nvs_config.c:nvs_config_load` | NVS 解析逻辑 |
| `wasm_runtime.c:wasm_on_csi` | WASM 模块分发 |
| `mock_csi.c:mock_generate_csi_frame` | 合成帧生成 |

### 3.4 与 Mock CSI 生成器的集成

当 `CONFIG_CSI_MOCK_ENABLED=y` 时，固件使用模拟 CSI 数据而非真实 WiFi CSI：

```c
// main/main.c
#ifdef CONFIG_CSI_MOCK_ENABLED
    esp_err_t mock_ret = mock_csi_init(CONFIG_CSI_MOCK_SCENARIO);
    // 启动模拟 CSI 生成器
#else
    csi_collector_init();  // 真实 WiFi CSI
#endif
```

### 3.5 数据结构

**调试配置结构** (`launch.json`):
```json
{
    "version": "0.2.0",
    "configurations": [DebugConfig]
}
```

**DebugConfig 对象**:
- `name`: 显示在 VS Code 调试下拉框中的名称
- `type`: 调试器类型
- `request`: 请求类型 (launch/attach)
- `program`: ELF 文件路径
- `setupCommands`: GDB 初始化命令数组

---

## 4. 关键代码路径与文件引用

### 4.1 直接相关文件

| 文件 | 路径 | 作用 |
|------|------|------|
| `launch.json` | `.vscode/launch.json` | VS Code 调试配置（本研究对象） |

### 4.2 被调试的固件代码

| 文件 | 路径 | 功能 |
|------|------|------|
| `main.c` | `firmware/esp32-csi-node/main/main.c` | 固件入口，初始化所有子系统 |
| `mock_csi.c` | `firmware/esp32-csi-node/main/mock_csi.c` | 模拟 CSI 生成器 (ADR-061) |
| `mock_csi.h` | `firmware/esp32-csi-node/main/mock_csi.h` | 模拟 CSI 头文件 |
| `edge_processing.c` | `firmware/esp32-csi-node/main/edge_processing.c` | 边缘处理管道 |
| `edge_processing.h` | `firmware/esp32-csi-node/main/edge_processing.h` | 边缘处理头文件 |
| `csi_collector.c` | `firmware/esp32-csi-node/main/csi_collector.c` | CSI 收集器 |
| `nvs_config.c` | `firmware/esp32-csi-node/main/nvs_config.c` | NVS 配置加载 |

### 4.3 测试与脚本支持

| 文件 | 路径 | 作用 |
|------|------|------|
| `qemu-esp32s3-test.sh` | `scripts/qemu-esp32s3-test.sh` | QEMU 测试运行脚本 |
| `qemu-cli.sh` | `scripts/qemu-cli.sh` | 统一 QEMU 测试 CLI |
| `validate_qemu_output.py` | `scripts/validate_qemu_output.py` | UART 输出验证器 |
| `sdkconfig.qemu` | `firmware/esp32-csi-node/sdkconfig.qemu` | QEMU 专用 sdkconfig |

### 4.4 文档引用

| 文件 | 路径 | 相关章节 |
|------|------|----------|
| `ADR-061` | `docs/adr/ADR-061-qemu-esp32s3-firmware-testing.md` | Layer 4: GDB Remote Debugging |
| `README.md` | `firmware/esp32-csi-node/README.md` | GDB Debugging 章节 |

---

## 5. 依赖与外部交互

### 5.1 外部工具依赖

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| `xtensa-esp-elf-gdb` | Xtensa 架构 GDB 调试器 | ESP-IDF 工具链 |
| `qemu-system-xtensa` | ESP32-S3 模拟器 | Espressif QEMU fork |
| VS Code C/C++ 扩展 | 调试支持 | VS Code 市场 |

### 5.2 与 QEMU 的交互

```
VS Code ──▶ launch.json ──▶ cppdbg ──▶ xtensa-esp-elf-gdb
                                          │
                                          ▼
                                    TCP localhost:1234
                                          │
                                          ▼
                                    QEMU GDB stub
                                          │
                                          ▼
                                    ESP32-S3 固件执行
```

### 5.3 与构建系统的交互

`launch.json` 引用的 ELF 文件由 ESP-IDF 构建系统生成：

```bash
# 构建命令
idf.py -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.qemu" build

# 输出文件
firmware/esp32-csi-node/build/esp32-csi-node.elf
```

### 5.4 与测试脚本的交互

测试脚本 `qemu-esp32s3-test.sh` 可以配合调试配置使用：

```bash
# 启动 QEMU 并暂停等待调试器
qemu-system-xtensa -machine esp32s3 -s -S ...

# 然后在 VS Code 中按 F5 启动调试
```

---

## 6. 风险、边界与改进建议

### 6.1 当前限制与风险

| 风险/限制 | 描述 | 严重程度 |
|-----------|------|----------|
| 硬编码路径 | `program` 字段使用硬编码的 `${workspaceFolder}` 路径 | 低 |
| 单目标支持 | 仅支持 `esp32-csi-node.elf`，不支持其他固件 | 低 |
| GDB 路径假设 | 假设 `xtensa-esp-elf-gdb` 在 PATH 中 | 中 |
| 端口冲突 | 固定使用 1234 端口，可能与其他服务冲突 | 低 |
| 无硬件调试配置 | 缺少 JTAG/OpenOCD 硬件调试配置 | 中 |

### 6.2 边界条件

1. **硬件断点限制**: ESP32-S3 仅有 2 个硬件断点，超过会导致错误
2. **QEMU 版本依赖**: 需要 Espressif 的 QEMU fork，标准 QEMU 不支持 ESP32-S3
3. **固件必须已构建**: 调试前必须成功构建生成 `.elf` 文件
4. **单会话限制**: 同一时间只能有一个调试器连接到 QEMU GDB stub

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加变量支持**
   ```json
   "program": "${workspaceFolder}/firmware/esp32-csi-node/build/${input:firmwareName}.elf"
   ```

2. **添加多目标支持**
   ```json
   "configurations": [
       { "name": "QEMU ESP32-S3 Debug", ... },
       { "name": "JTAG ESP32-S3 Debug", ... },
       { "name": "QEMU ESP32 Debug (attach)", ... }
   ]
   ```

3. **添加预启动任务**
   ```json
   "preLaunchTask": "build-firmware"
   ```

#### 6.3.2 中期改进

1. **添加 tasks.json**
   配合 `launch.json` 提供构建、清理、烧录等任务

2. **添加 settings.json**
   配置 C/C++ 扩展的 IntelliSense 路径

3. **添加 c_cpp_properties.json**
   配置 ESP-IDF 头文件路径，提供代码补全

#### 6.3.3 长期改进

1. **集成 Cortex-Debug 扩展**
   考虑使用专门的嵌入式调试扩展替代通用 cppdbg

2. **添加 Live Watch 支持**
   实时监控变量值变化

3. **添加 RTOS 感知调试**
   显示 FreeRTOS 任务状态、队列、信号量等

### 6.4 验证清单

- [ ] `xtensa-esp-elf-gdb` 可在命令行执行
- [ ] QEMU 已安装并支持 ESP32-S3 (`qemu-system-xtensa --machine help | grep esp32`)
- [ ] 固件已构建，`.elf` 文件存在
- [ ] 1234 端口未被占用 (`lsof -i :1234`)
- [ ] VS Code C/C++ 扩展已安装

---

## 7. 附录

### 7.1 相关 ADR

| ADR | 标题 | 关联 |
|-----|------|------|
| ADR-061 | QEMU ESP32-S3 Emulation for Firmware Testing | 本配置的主要使用场景 |
| ADR-018 | CSI Binary Frame Format | 调试的固件功能 |
| ADR-039 | Edge Intelligence | 调试的固件功能 |
| ADR-040 | WASM Programmable Sensing | 调试的固件功能 |

### 7.2 快速开始

```bash
# 1. 构建固件
cd firmware/esp32-csi-node
idf.py -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.qemu" build

# 2. 启动 QEMU 并等待调试器
qemu-system-xtensa -machine esp32s3 -nographic \
  -drive file=build/qemu_flash.bin,if=mtd,format=raw \
  -serial mon:stdio -s -S

# 3. 在 VS Code 中按 F5 启动调试
```

### 7.3 故障排查

| 问题 | 原因 | 解决 |
|------|------|------|
"Unable to start debugging" | GDB 未找到 | 安装 ESP-IDF 工具链 |
"Connection refused" | QEMU 未启动或未使用 -s | 检查 QEMU 命令行 |
"No symbol table loaded" | ELF 文件不匹配 | 重新构建固件 |
"Cannot insert breakpoint" | 硬件断点超限 | 减少断点数量至 2 个 |

---

**文档结束**
