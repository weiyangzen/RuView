# build_firmware.ps1 研究文档

## 场景与职责

`build_firmware.ps1` 是 ESP32-S3 CSI Node 固件的 Windows PowerShell 构建脚本，用于在 Windows 环境下自动化完成固件的清理、编译和烧录流程。该脚本解决了 MSYS/MinGW 环境与 ESP-IDF 工具链的兼容性问题，确保在 Windows 原生 PowerShell 环境中能够正确调用 ESP-IDF 工具链。

### 核心职责
1. **环境隔离**：清除 MSYS 环境变量，避免 ESP-IDF 的 MinGW 拒绝机制触发
2. **工具链配置**：硬编码 ESP-IDF v5.4 的工具路径，确保构建环境一致性
3. **构建自动化**：执行 `fullclean` → `build` → `flash` 的完整流程
4. **错误处理**：根据构建结果决定是否执行烧录步骤

---

## 功能点目的

### 1. MSYS 环境清理（第 2-8 行）

```powershell
Remove-Item env:MSYSTEM -ErrorAction SilentlyContinue
Remove-Item env:MSYSTEM_CARCH -ErrorAction SilentlyContinue
# ... 共 7 个环境变量
```

**目的**：ESP-IDF 检测到 MSYS/MinGW 环境变量时会拒绝执行，提示用户使用 ESP-IDF Command Prompt。此脚本通过显式删除这些变量，允许在普通 PowerShell 会话中直接调用 ESP-IDF 工具。

**涉及的环境变量**：
- `MSYSTEM`, `MSYSTEM_CARCH`, `MSYSTEM_CHOST`, `MSYSTEM_PREFIX`
- `MINGW_CHOST`, `MINGW_PACKAGE_PREFIX`, `MINGW_PREFIX`

### 2. ESP-IDF 工具链路径配置（第 10-13 行）

```powershell
$env:IDF_PATH = "C:\Users\ruv\esp\v5.4\esp-idf"
$env:IDF_TOOLS_PATH = "C:\Espressif\tools"
$env:IDF_PYTHON_ENV_PATH = "C:\Espressif\tools\python\v5.4\venv"
$env:PATH = "...xtensa-esp-elf\bin;...cmake\bin;...ninja;..."
```

**目的**：硬编码 ESP-IDF v5.4 的完整工具链路径，确保：
- 使用正确的 ESP-IDF 版本（v5.4）
- 使用正确的交叉编译器（xtensa-esp-elf-gcc v14.2.0）
- 使用正确的构建工具（CMake 3.30.2, Ninja 1.12.1）
- 使用正确的 Python 虚拟环境

**路径组件**：
| 路径 | 用途 |
|------|------|
| `xtensa-esp-elf/esp-14.2.0_20241119` | Xtensa 交叉编译器 |
| `cmake/3.30.2` | 构建系统 |
| `ninja/1.12.1` | 快速构建工具 |
| `ccache/4.10.2` | 编译缓存 |
| `idf-exe/1.0.3` | ESP-IDF 可执行工具 |
| `python/v5.4/venv` | Python 虚拟环境 |

### 3. 工作目录切换（第 15 行）

```powershell
Set-Location "C:\Users\ruv\Projects\wifi-densepose\firmware\esp32-csi-node"
```

**目的**：切换到固件源码目录，确保 `idf.py` 命令在正确的上下文中执行。

### 4. 构建流程（第 20-31 行）

```powershell
# 清理构建缓存
& $python $idf fullclean

# 构建固件
& $python $idf build

# 条件烧录
if ($LASTEXITCODE -eq 0) {
    & $python $idf -p COM7 flash
}
```

**目的**：
1. `fullclean`：清除之前的构建缓存，避免增量构建导致的奇怪问题
2. `build`：编译固件，生成二进制文件
3. `flash`：仅在构建成功时烧录到 COM7 端口

**硬编码参数**：
- 串口：`COM7`（Windows 典型 ESP32 串口）
- 目标 IP：注释中提及 `192.168.1.20:5005`（UDP 数据聚合器地址）
- SSID：注释中提及 `ruv.net`（WiFi 网络名称）

---

## 具体技术实现

### 关键流程

```
┌─────────────────┐
│  清除 MSYS 变量  │
└────────┬────────┘
         ▼
┌─────────────────┐
│ 设置 ESP-IDF 环境 │
└────────┬────────┘
         ▼
┌─────────────────┐
│   idf.py fullclean │
└────────┬────────┘
         ▼
┌─────────────────┐     ┌───────────┐
│    idf.py build  │────▶│ 成功?     │
└─────────────────┘     └─────┬─────┘
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
              ┌─────────┐         ┌──────────┐
              │ 是      │         │ 否       │
              │ idf.py  │         │ 输出错误 │
              │ -p COM7 │         │ 退出码   │
              │ flash   │         │          │
              └─────────┘         └──────────┘
```

### 数据结构

无复杂数据结构，主要使用 PowerShell 环境变量和字符串变量。

### 命令执行

| 命令 | 功能 | 依赖 |
|------|------|------|
| `idf.py fullclean` | 删除 `build/` 目录 | ESP-IDF Python 脚本 |
| `idf.py build` | CMake 配置 + Ninja 构建 | 完整工具链 |
| `idf.py -p COM7 flash` | 通过串口烧录固件 | esptool.py |

---

## 关键代码路径与文件引用

### 脚本内部引用

| 行号 | 代码 | 说明 |
|------|------|------|
| 17 | `$python = "$env:IDF_PYTHON_ENV_PATH\Scripts\python.exe"` | Python 解释器路径 |
| 18 | `$idf = "$env:IDF_PATH\tools\idf.py"` | ESP-IDF 主脚本 |
| 21 | `& $python $idf fullclean` | 调用清理命令 |
| 24 | `& $python $idf build` | 调用构建命令 |
| 28 | `& $python $idf -p COM7 flash` | 调用烧录命令 |

### 外部依赖文件

| 路径 | 类型 | 用途 |
|------|------|------|
| `C:\Users\ruv\esp\v5.4\esp-idf\tools\idf.py` | Python 脚本 | ESP-IDF 主入口 |
| `C:\Espressif\tools\python\v5.4\venv\Scripts\python.exe` | 可执行文件 | Python 解释器 |
| `firmware/esp32-csi-node/CMakeLists.txt` | CMake 配置 | 项目构建配置 |
| `firmware/esp32-csi-node/main/CMakeLists.txt` | CMake 配置 | 主组件源文件列表 |
| `firmware/esp32-csi-node/partitions_4mb.csv` | 分区表 | 4MB Flash 分区布局 |

### 输出文件

| 路径 | 说明 |
|------|------|
| `build/esp32-csi-node.bin` | 固件二进制文件 |
| `build/bootloader/bootloader.bin` | 引导加载程序 |
| `build/partition_table/partition-table.bin` | 分区表 |

---

## 依赖与外部交互

### 系统依赖

| 依赖项 | 版本 | 用途 |
|--------|------|------|
| Windows PowerShell | 5.1+ | 脚本执行环境 |
| ESP-IDF | v5.4 | 开发框架 |
| Python | 3.11+ (venv) | 构建脚本运行 |
| Xtensa GCC | 14.2.0 | 交叉编译器 |
| CMake | 3.30.2 | 构建系统生成 |
| Ninja | 1.12.1 | 构建执行 |

### 硬件依赖

| 设备 | 用途 |
|------|------|
| ESP32-S3 开发板 | 目标设备 |
| USB 转串口 (COM7) | 固件烧录 |

### 与 provision.py 的关系

```
build_firmware.ps1          provision.py
       │                         │
       │    ┌─────────────────┐   │
       └───▶│ 编译固件二进制   │◀──┘
            │ (包含默认配置)   │
            └────────┬────────┘
                     │
                     ▼
            ┌─────────────────┐
            │  烧录固件到设备  │
            └────────┬────────┘
                     │
                     ▼
            ┌─────────────────┐
            │ provision.py 配置 │
            │ NVS 分区参数     │
            │ (WiFi/目标IP等)  │
            └─────────────────┘
```

`build_firmware.ps1` 编译的固件包含 Kconfig 默认配置，而 `provision.py` 可以在不重新编译的情况下通过 NVS 分区覆盖这些配置。

---

## 风险、边界与改进建议

### 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 硬编码路径 | 高 | 路径 `C:\Users\ruv\...` 和 `COM7` 是开发者特定配置，其他机器上需要修改 |
| 无参数化 | 中 | 无法通过命令行指定串口、目标 IP 或 SSID |
| 版本锁定 | 中 | 硬编码 ESP-IDF v5.4，升级需要修改脚本 |
| 无错误恢复 | 低 | 构建失败后仅输出退出码，无自动重试或回滚 |
| 单平台 | 低 | 仅支持 Windows，无 Linux/macOS 等价脚本 |

### 边界条件

| 边界 | 行为 |
|------|------|
| ESP-IDF 未安装 | 脚本会失败，因为路径不存在 |
| 设备未连接 COM7 | `flash` 步骤会失败，但构建成功 |
| 构建缓存损坏 | `fullclean` 会清除并重新构建 |
| 低磁盘空间 | 构建过程中可能失败 |

### 改进建议

#### 1. 参数化配置（高优先级）

```powershell
param(
    [string]$Port = "COM7",
    [string]$TargetIP = "192.168.1.20",
    [int]$TargetPort = 5005,
    [string]$SSID = "ruv.net",
    [string]$IDFPath = "C:\Users\ruv\esp\v5.4\esp-idf"
)
```

#### 2. 动态路径检测（中优先级）

```powershell
# 尝试从环境变量或注册表检测 ESP-IDF 安装
$envIDF = $env:IDF_PATH
if (-not $envIDF) {
    # 尝试默认安装路径
    $envIDF = "C:\Espressif\frameworks\esp-idf-v5.4"
}
```

#### 3. 串口自动检测（中优先级）

```powershell
# 自动查找 ESP32 设备
$espPort = Get-PnpDevice -Class Ports | Where-Object { $_.FriendlyName -like "*USB-SERIAL*" } | Select-Object -First 1
```

#### 4. 与 provision.py 集成（低优先级）

在构建成功后自动调用 `provision.py` 进行配置：

```powershell
if ($LASTEXITCODE -eq 0) {
    & $python $idf -p $Port flash
    # 自动配置 NVS
    & python provision.py --port $Port --ssid $SSID --target-ip $TargetIP
}
```

#### 5. 跨平台支持（低优先级）

创建等效的 Bash 脚本 `build_firmware.sh` 用于 Linux/macOS 环境。

### 相关 ADR 引用

- **ADR-018**: CSI Node 固件架构设计
- **ADR-029**: 多频信道跳变和 TDM 支持
- **ADR-060**: 信道覆盖和 MAC 过滤
