# v1/src/sensing/mac_wifi.swift 研究文档

## 场景与职责

该文件是 WiFi-DensePose 项目在 **macOS 平台的原生 WiFi 数据采集工具**。由于 macOS 不提供类似 Linux `/proc/net/wireless` 的接口，且系统安全限制阻止直接访问 WiFi 驱动信息，因此需要使用 Apple 官方的 **CoreWLAN** 框架通过 Swift 实现原生采集。

核心职责：
1. **原生 WiFi 接口访问**：使用 `CWWiFiClient` 获取 RSSI、噪声、传输速率
2. **高频采样**：以 ~10Hz 频率持续采集
3. **JSON 输出**：将数据格式化为 JSON Lines，便于 Python 解析
4. **进程间通信**：作为子进程被 Python 的 `MacosWifiCollector` 调用

## 功能点目的

### 1. CoreWLAN 接口访问

```swift
guard let interface = CWWiFiClient.shared().interface() else {
    fputs("{\"error\": \"No WiFi interface found\"}\n", stderr)
    exit(1)
}
```

- 获取默认 WiFi 接口（通常是 `en0`）
- 错误时输出 JSON 错误信息到 stderr

### 2. 高频采样循环

```swift
let interval: TimeInterval = 0.1  // 100ms = 10Hz

while true {
    let timestamp = Date().timeIntervalSince1970
    let rssi = interface.rssiValue()       // RSSI (dBm)
    let noise = interface.noiseMeasurement() // 噪声 (dBm)
    let txRate = interface.transmitRate()   // 传输速率 (Mbps)
    // ...
    Thread.sleep(forTimeInterval: interval)
}
```

### 3. JSON Lines 输出格式

```swift
let json = """
{"timestamp": \(timestamp), "rssi": \(rssi), "noise": \(noise), "tx_rate": \(txRate)}
"""
print(json)
```

输出示例：
```json
{"timestamp": 1712304567.89, "rssi": -50, "noise": -90, "tx_rate": 866.0}
```

### 4. 无缓冲输出

```swift
setbuf(stdout, nil)  // 禁用 stdout 缓冲
```

确保数据实时传输到 Python 进程，避免行缓冲导致的延迟。

## 具体技术实现

### 完整代码结构

```swift
import Foundation    // 基础功能：Date, JSON, 线程
import CoreWLAN      // Apple WiFi 框架

// 主函数
func main() {
    // 1. 获取 WiFi 接口
    guard let interface = CWWiFiClient.shared().interface() else {
        // 错误处理
    }
    
    // 2. 配置无缓冲输出
    setbuf(stdout, nil)
    
    // 3. 采样循环
    let interval: TimeInterval = 0.1
    while true {
        // 采集数据
        // 输出 JSON
        // 睡眠
    }
}

// 程序入口
main()
```

### CoreWLAN API 详解

| API | 返回类型 | 说明 | 单位 |
|-----|---------|------|------|
| `CWWiFiClient.shared().interface()` | `CWInterface?` | 默认 WiFi 接口 | - |
| `interface.rssiValue()` | `Int` | 接收信号强度 | dBm |
| `interface.noiseMeasurement()` | `Int` | 噪声 floor | dBm |
| `interface.transmitRate()` | `Double` | 当前传输速率 | Mbps |

**注意**：CoreWLAN 需要应用运行在 macOS 上，且用户需要有 WiFi 访问权限。

### Python 端集成

在 `rssi_collector.py` 中，`MacosWifiCollector` 类使用该 Swift 工具：

```python
class MacosWifiCollector:
    def __init__(self, ...):
        # 自动编译 Swift 工具
        self.swift_src = os.path.join(base_dir, "mac_wifi.swift")
        self.swift_bin = os.path.join(base_dir, "mac_wifi")
    
    def start(self):
        # 编译（如需要）
        if not os.path.exists(self.swift_bin):
            subprocess.run(["swiftc", "-O", "-o", self.swift_bin, self.swift_src], ...)
        
        # 启动子进程
        self._process = subprocess.Popen([self.swift_bin], stdout=subprocess.PIPE, ...)
        
        # 读取并解析 JSON 输出
        for line in self._process.stdout:
            data = json.loads(line)
            sample = WifiSample(...)
```

## 关键代码路径与文件引用

### 内部依赖

```
mac_wifi.swift
└── (编译后) mac_wifi 可执行文件
    └── rssi_collector.py::MacosWifiCollector
```

### 编译流程

```bash
# 由 Python 自动执行
swiftc -O -o mac_wifi mac_wifi.swift
```

- `-O`：优化级别，启用编译器优化
- 输出可执行文件与源文件同目录

### 外部调用方

| 文件 | 使用方式 |
|-----|---------|
| `v1/src/sensing/rssi_collector.py` | `MacosWifiCollector` 类编译并执行该 Swift 程序 |

## 依赖与外部交互

### 系统依赖

| 依赖 | 用途 | 安装方式 |
|-----|------|---------|
| macOS 10.10+ | CoreWLAN 框架最低版本 | 系统自带 |
| Xcode Command Line Tools | `swiftc` 编译器 | `xcode-select --install` |
| CoreWLAN.framework | WiFi 接口访问 | 系统自带 |
| Foundation.framework | 基础功能 | 系统自带 |

### Python 集成依赖

```python
# rssi_collector.py 中
import subprocess
import json
import os
```

### 运行时权限

- 无需特殊权限即可读取 RSSI
- 但应用需要被允许访问 WiFi 信息（系统偏好设置）

## 风险、边界与改进建议

### 风险

1. **编译依赖**
   - 目标系统必须安装 Xcode Command Line Tools
   - 首次运行时编译可能耗时数秒
   - 建议：预编译二进制文件分发

2. **采样率限制**
   ```swift
   let interval: TimeInterval = 0.1
   ```
   - 实际采样率受系统调度影响，可能低于 10Hz
   - CoreWLAN 本身可能有内部缓存

3. **接口变化**
   - CoreWLAN API 可能在 macOS 版本间变化
   - 当前代码使用基础 API，相对稳定

4. **错误处理不足**
   - 仅检测接口是否存在
   - 未处理 WiFi 断开、权限拒绝等运行时错误

### 边界条件

1. **WiFi 未连接**
   - `rssiValue()` 可能返回固定值（如 -100）
   - Python 端需要检测并处理

2. **多接口系统**
   - `CWWiFiClient.shared().interface()` 返回默认接口
   - 无法选择特定接口（如同时有内置 WiFi 和 USB WiFi）

3. **睡眠/唤醒**
   - 系统睡眠时采集会暂停
   - 唤醒后需要重新初始化

### 改进建议

1. **增强错误处理**
   ```swift
   func main() {
       guard let interface = CWWiFiClient.shared().interface() else {
           printError("No WiFi interface found")
           exit(1)
       }
       
       // 检查 WiFi 是否启用
       guard interface.powerOn() else {
           printError("WiFi is turned off")
           exit(1)
       }
       
       // 检查是否关联到网络
       guard interface.ssid() != nil else {
           printError("Not connected to any network")
           exit(1)
       }
       
       // ...
   }
   
   func printError(_ message: String) {
       let errorJson = "{\"error\": \"\(message)\"}"
       fputs(errorJson + "\n", stderr)
   }
   ```

2. **可配置采样率**
   ```swift
   // 通过命令行参数接收采样率
   let arguments = CommandLine.arguments
   let interval = arguments.count > 1 ? Double(arguments[1])! : 0.1
   ```

3. **信号处理**
   ```swift
   // 添加信号处理，优雅退出
   signal(SIGINT) { _ in
       exit(0)
   }
   ```

4. **批量输出**
   ```swift
   // 减少 IPC 开销，批量输出
   var batch: [[String: Any]] = []
   while true {
       // ...采集...
       batch.append(["timestamp": timestamp, "rssi": rssi, ...])
       
       if batch.count >= 10 {
           let json = try! JSONSerialization.data(withJSONObject: batch)
           print(String(data: json, encoding: .utf8)!)
           batch.removeAll()
       }
   }
   ```

5. **预编译分发**
   ```bash
   # 在 CI 中预编译，随 Python 包分发
   swiftc -O -static-stdlib -o mac_wifi mac_wifi.swift
   # -static-stdlib 静态链接 Swift 运行时，减少目标系统依赖
   ```

6. **添加更多指标**
   ```swift
   let json = """
   {
       "timestamp": \(timestamp),
       "rssi": \(rssi),
       "noise": \(noise),
       "tx_rate": \(txRate),
       "ssid": "\(interface.ssid() ?? "unknown")",
       "channel": \(interface.wlanChannel()?.channelNumber ?? 0),
       "bssid": "\(interface.bssid() ?? "unknown")"
   }
   """
   ```
