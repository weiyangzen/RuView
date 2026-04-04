# read_serial.ps1 研究文档

## 场景与职责

`read_serial.ps1` 是一个极简的 Windows PowerShell 串口读取脚本，用于快速查看 ESP32-S3 CSI Node 设备的串口输出日志。该脚本在开发和调试阶段使用，帮助开发者验证设备启动、WiFi 连接、CSI 数据采集等关键流程的输出信息。

### 核心职责

1. **串口连接**：建立与 ESP32 设备串口的连接
2. **日志读取**：读取并显示设备的 UART 输出
3. **超时控制**：防止无限阻塞，支持优雅退出
4. **开发调试**：快速验证设备状态，无需打开完整 IDE

---

## 功能点目的

### 1. 串口初始化（第 1-4 行）

```powershell
$p = New-Object System.IO.Ports.SerialPort('COM7', 115200)
$p.ReadTimeout = 5000
$p.Open()
Start-Sleep -Milliseconds 200
```

**目的**：建立与 ESP32 的串口通信。

**参数说明**：
| 参数 | 值 | 说明 |
|------|-----|------|
| 端口 | `COM7` | Windows 典型 ESP32 USB-串口端口 |
| 波特率 | `115200` | ESP-IDF 默认 UART 波特率 |
| 读取超时 | `5000ms` | 5 秒无数据则抛出超时异常 |
| 启动延迟 | `200ms` | 等待串口稳定 |

### 2. 数据读取循环（第 6-13 行）

```powershell
for ($i = 0; $i -lt 60; $i++) {
    try {
        $line = $p.ReadLine()
        Write-Host $line
    } catch {
        break
    }
}
```

**目的**：读取最多 60 行串口输出或直到超时。

**流程逻辑**：
- 循环 60 次，每次读取一行
- 成功读取则输出到控制台
- 超时（无数据）则跳出循环
- 循环结束或异常后关闭串口

### 3. 资源清理（第 14 行）

```powershell
$p.Close()
```

**目的**：释放串口资源，避免端口被占用。

---

## 具体技术实现

### 关键流程

```
┌─────────────────┐
│ 创建 SerialPort  │
│ (COM7, 115200)  │
└────────┬────────┘
         ▼
┌─────────────────┐
│   设置超时 5s   │
└────────┬────────┘
         ▼
┌─────────────────┐
│    Open()       │
└────────┬────────┘
         ▼
┌─────────────────┐
│   延迟 200ms    │
└────────┬────────┘
         ▼
┌─────────────────┐     ┌───────────┐
│   读取一行      │────▶│ 成功?     │
│   ReadLine()    │     └─────┬─────┘
└─────────────────┘           │
                    ┌─────────┴─────────┐
                    ▼                   ▼
              ┌─────────┐         ┌──────────┐
              │ 是      │         │ 否 (超时)│
              │ 输出    │         │ break    │
              │ 循环    │         │          │
              └─────────┘         └──────────┘
                     │
         ┌───────────┴───────────┐
         │ 循环 60 次或 break    │
         └───────────┬───────────┘
                     ▼
              ┌─────────┐
              │ Close() │
              └─────────┘
```

### 数据结构

无复杂数据结构，使用 PowerShell 的 `System.IO.Ports.SerialPort` 类：

| 属性/方法 | 类型 | 说明 |
|-----------|------|------|
| `SerialPort` | 类 | .NET 串口通信类 |
| `ReadTimeout` | 属性 | 读取操作超时时间（毫秒） |
| `Open()` | 方法 | 打开串口连接 |
| `ReadLine()` | 方法 | 读取一行文本（以换行符分隔） |
| `Close()` | 方法 | 关闭串口连接 |

### 异常处理

```powershell
try {
    $line = $p.ReadLine()
    Write-Host $line
} catch {
    break
}
```

**异常场景**：
| 场景 | 异常类型 | 处理 |
|------|----------|------|
| 读取超时 | `TimeoutException` | 跳出循环 |
| 串口断开 | `IOException` | 跳出循环 |
| 端口被占用 | `UnauthorizedAccessException` | 脚本启动失败 |

---

## 关键代码路径与文件引用

### 脚本内部

| 行号 | 代码 | 说明 |
|------|------|------|
| 1 | `New-Object System.IO.Ports.SerialPort('COM7', 115200)` | 创建串口对象 |
| 2 | `$p.ReadTimeout = 5000` | 设置 5 秒超时 |
| 3 | `$p.Open()` | 打开串口 |
| 4 | `Start-Sleep -Milliseconds 200` | 等待稳定 |
| 6-13 | `for` 循环读取 | 主读取逻辑 |
| 14 | `$p.Close()` | 关闭串口 |

### 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `System.IO.Ports.SerialPort` | .NET 类 | 串口通信 |
| `COM7` | 硬件端口 | ESP32 USB-串口 |
| ESP32 设备 | 硬件 | 输出日志的源设备 |

### 与固件的关联

该脚本读取的是 ESP32 固件通过 `ESP_LOGI()`/`ESP_LOGE()` 等宏输出的日志：

```c
// firmware/esp32-csi-node/main/main.c
ESP_LOGI(TAG, "ESP32-S3 CSI Node (ADR-018) — Node ID: %d", g_nvs_config.node_id);
ESP_LOGI(TAG, "Connected to WiFi");
ESP_LOGI(TAG, "CSI streaming active → %s:%d", ...);
```

**典型输出示例**：
```
I (1234) main: ESP32-S3 CSI Node (ADR-018) — Node ID: 1
I (1245) wifi: Connected to WiFi
I (1256) stream_sender: UDP sender initialized: 192.168.1.20:5005
I (1267) csi_collector: CSI collection initialized (node_id=1, channel=6)
```

---

## 依赖与外部交互

### 系统依赖

| 依赖项 | 版本 | 用途 |
|--------|------|------|
| Windows PowerShell | 5.1+ | 脚本执行环境 |
| .NET Framework | 4.5+ | `System.IO.Ports` 支持 |
| USB-串口驱动 | - | CH340/CP2102 等驱动 |

### 硬件依赖

| 设备 | 用途 |
|------|------|
| ESP32-S3 开发板 | 日志输出源 |
| USB 数据线 | 物理连接 |
| USB-串口转换器 | CH340/CP2102 等 |

### 与 build_firmware.ps1 的关系

```
build_firmware.ps1          read_serial.ps1
        │                         │
        │    ┌───────────────┐    │
        └───▶│ 编译并烧录固件 │    │
             │ 到 ESP32       │    │
             └───────┬───────┘    │
                     │            │
                     ▼            │
             ┌───────────────┐    │
             │ 设备重启并    │◀───┤
             │ 输出日志到    │    │ 读取并显示
             │ UART (COM7)   │────┤ 日志
             └───────────────┘    │
                                  │
                             ┌────┴────┐
                             │ 开发者   │
                             │ 查看输出 │
                             └─────────┘
```

---

## 风险、边界与改进建议

### 当前风险

| 风险点 | 严重程度 | 说明 |
|--------|----------|------|
| 硬编码端口 | 高 | `COM7` 可能因设备/系统而异 |
| 无波特率检测 | 中 | 固件可能使用非标准波特率 |
| 无日志保存 | 中 | 无法保存日志用于后续分析 |
| 固定行数限制 | 低 | 60 行可能不足以查看完整启动日志 |
| 无过滤功能 | 低 | 无法筛选特定 TAG 的日志 |

### 边界条件

| 边界 | 行为 |
|------|------|
| 端口被占用 | `Open()` 抛出异常，脚本失败 |
| 设备未连接 | `Open()` 可能成功但读取超时 |
| 波特率不匹配 | 输出乱码 |
| 无数据输出 | 5 秒后超时退出 |
| 大量数据 | 仅读取前 60 行 |

### 改进建议

#### 1. 参数化端口和波特率（高优先级）

```powershell
param(
    [string]$Port = "COM7",
    [int]$BaudRate = 115200,
    [int]$MaxLines = 60,
    [int]$TimeoutMs = 5000
)
```

#### 2. 端口自动检测（中优先级）

```powershell
# 自动查找 ESP32 设备
$espPort = Get-PnpDevice -Class Ports | 
    Where-Object { $_.FriendlyName -match "USB-SERIAL|CP210|CH340" } |
    Select-Object -First 1
if ($espPort) {
    $Port = $espPort.Name -replace ".*\((COM\d+)\).*", '$1'
}
```

#### 3. 日志保存功能（中优先级）

```powershell
param([string]$LogFile = "esp32_log_$(Get-Date -Format 'yyyyMMdd_HHmmss').txt")

# 在循环中写入文件
$line | Tee-Object -FilePath $LogFile -Append
```

#### 4. 持续监控模式（低优先级）

```powershell
param([switch]$Follow)

if ($Follow) {
    # 无限循环，Ctrl+C 退出
    while ($true) {
        try {
            $line = $p.ReadLine()
            Write-Host $line
        } catch {
            Start-Sleep -Milliseconds 100
        }
    }
}
```

#### 5. TAG 过滤（低优先级）

```powershell
param([string[]]$FilterTags = @("main", "csi_collector"))

# 在输出前过滤
if ($FilterTags.Count -eq 0 -or ($line -match ($FilterTags -join '|'))) {
    Write-Host $line
}
```

#### 6. 彩色输出（低优先级）

```powershell
# 根据日志级别着色
if ($line -match "E \(") {
    Write-Host $line -ForegroundColor Red
} elseif ($line -match "W \(") {
    Write-Host $line -ForegroundColor Yellow
} else {
    Write-Host $line
}
```

### 相关 ADR 引用

- **ADR-018**: CSI Node 固件架构，定义日志输出格式
- **ADR-061**: QEMU 模拟模式，可能需要不同的日志读取方式
