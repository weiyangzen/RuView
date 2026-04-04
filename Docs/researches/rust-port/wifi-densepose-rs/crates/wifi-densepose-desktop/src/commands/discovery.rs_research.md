# discovery.rs 深度研究文档

## 1. 场景与职责

`discovery.rs` 是 RuView WiFi DensePose 桌面应用的节点发现模块，负责在本地网络中自动发现 ESP32 CSI 设备节点。该模块是设备管理的核心入口，为后续的固件刷写、OTA 更新、配置下发等操作提供目标设备列表。

**核心职责：**
- 通过 mDNS (Bonjour/Avahi) 协议发现网络中的 RuView 节点
- 通过 UDP 广播信标发现未注册或 mDNS 不可用的节点
- 枚举系统串口并识别 ESP32 兼容的 USB-to-Serial 芯片
- 通过串口直接配置 ESP32 的 WiFi 凭证

**使用场景：**
- 用户首次使用应用时扫描网络中的设备
- 定期自动发现以检测新加入或离线的节点
- 固件刷写前识别可连接的串口
- 设备配网时通过串口下发 WiFi 配置

---

## 2. 功能点目的

### 2.1 双模式节点发现 (`discover_nodes`)

**目的：** 结合 mDNS 和 UDP 广播两种机制，最大化设备发现覆盖率。

**策略说明：**
- **mDNS 模式**：利用 ESP32 的 mDNS 服务注册 (`_ruview._udp.local.`)，获取完整的设备元数据
- **UDP 广播模式**：向 255.255.255.255:5006 发送 `RUVIEW_DISCOVER` 信标，兼容未启用 mDNS 的设备
- **结果合并**：基于 MAC 地址去重，优先使用 mDNS 的完整信息

### 2.2 串口枚举与识别 (`list_serial_ports`)

**目的：** 为固件刷写提供可用的串口列表，并标记 ESP32 兼容端口。

**支持的芯片：**
- Silicon Labs CP210x (VID: 0x10C4, PID: 0xEA60/0xEA70)
- QinHeng CH340/CH341 (VID: 0x1A86, PID: 0x7523/0x5523)
- FTDI FT232 系列 (VID: 0x0403, PID: 0x6001/6010/6011/6014/6015)
- ESP32-S2/S3 原生 USB (VID: 0x303A)

### 2.3 WiFi 串口配置 (`configure_esp32_wifi`)

**目的：** 为尚未联网的 ESP32 设备下发 WiFi 凭证，使其能够加入网络。

**协议设计：**
- 波特率：115200
- 支持多种命令格式以兼容不同固件版本
- 自动发送重启命令使配置生效

---

## 3. 具体技术实现

### 3.1 mDNS 发现流程

```rust
async fn discover_via_mdns(timeout_duration: Duration) -> Result<Vec<DiscoveredNode>, String>
```

**实现细节：**
1. 使用 `mdns-sd` crate 创建 ServiceDaemon
2. 浏览 `_ruview._udp.local.` 服务类型
3. 解析 `ServiceEvent::ServiceResolved` 事件
4. 从 TXT 记录提取设备属性：
   - `chip`: 芯片类型 (esp32/esp32s2/esp32s3/esp32c3/esp32c6)
   - `role`: Mesh 角色 (coordinator/aggregator/node)
   - `mac`: 设备 MAC 地址
   - `node_id`: 节点 ID
   - `version`: 固件版本
   - `tdm_slot`/`tdm_total`: TDM 时隙信息
   - `edge_tier`: 边缘层级
   - `uptime`: 运行时间
   - `wasm`/`ota`/`csi`: 能力标志

**关键代码路径：**
```rust
// 行 96-141: mDNS 服务解析与节点构建
Ok(ServiceEvent::ServiceResolved(info)) => {
    let props = info.get_properties();
    let chip = match props.get("chip").map(|v| v.val_str()) {
        Some("esp32s2") => Chip::Esp32s2,
        Some("esp32s3") => Chip::Esp32s3,
        // ...
    };
    // 构建 DiscoveredNode
}
```

### 3.2 UDP 信标协议

**信标格式：**
```
请求: RUVIEW_DISCOVER
响应: RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>
```

**实现细节：**
- 绑定任意端口 (`0.0.0.0:0`)
- 启用广播模式 (`SO_BROADCAST`)
- 设置 100ms 读取超时
- 解析响应构建 `DiscoveredNode`

**关键代码路径：**
```rust
// 行 221-273: 信标响应解析
fn parse_beacon_response(data: &[u8], addr: SocketAddr) -> Option<DiscoveredNode> {
    let text = std::str::from_utf8(data).ok()?;
    let parts: Vec<&str> = text.split('|').collect();
    // 解析各部分构建节点信息
}
```

### 3.3 串口回退机制

**macOS 回退：**
```rust
#[cfg(target_os = "macos")]
{
    // 扫描 /dev/cu.usb* 设备
    if name.starts_with("cu.usb") { ... }
}
```

**Linux 回退：**
```rust
#[cfg(target_os = "linux")]
{
    // 扫描 /dev/ttyUSB* 和 /dev/ttyACM* 设备
    if name.starts_with("ttyUSB") || name.starts_with("ttyACM") { ... }
}
```

### 3.4 WiFi 配置协议

**命令序列：**
1. `wifi_config <ssid> <password>\r\n`
2. `wifi <ssid> <password>\r\n`
3. `set ssid <ssid>\r\n` + `set password <password>\r\n`
4. `reboot\r\n`

**响应检测：**
- 成功关键词：`ok`, `saved`, `configured`
- 超时：3 秒

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/
├── commands/
│   ├── discovery.rs          # 本文件
│   ├── mod.rs                # 模块导出
│   └── ...
├── domain/
│   ├── node.rs               # DiscoveredNode, NodeRegistry
│   └── ...
├── state.rs                  # AppState, DiscoveryState
└── lib.rs                    # Tauri 命令注册
```

### 4.2 类型依赖

| 类型 | 来源文件 | 用途 |
|------|----------|------|
| `DiscoveredNode` | `domain/node.rs` | 发现的节点数据结构 |
| `NodeRegistry` | `domain/node.rs` | MAC 去重注册表 |
| `MacAddress` | `domain/node.rs` | MAC 地址值对象 |
| `Chip` | `domain/node.rs` | ESP32 芯片类型枚举 |
| `MeshRole` | `domain/node.rs` | Mesh 网络角色枚举 |
| `HealthStatus` | `domain/node.rs` | 健康状态枚举 |
| `DiscoveryMethod` | `domain/node.rs` | 发现方法枚举 |
| `NodeCapabilities` | `domain/node.rs` | 节点能力标志 |
| `AppState` | `state.rs` | 全局应用状态 |

### 4.3 命令注册

**lib.rs 注册位置（行 12-16）：**
```rust
.invoke_handler(tauri::generate_handler![
    discovery::discover_nodes,
    discovery::list_serial_ports,
    discovery::configure_esp32_wifi,
    // ...
])
```

---

## 5. 依赖与外部交互

### 5.1 外部 crate 依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `mdns-sd` | 0.11 | mDNS 服务发现 |
| `tokio-serial` | 5.4 | 异步串口通信 |
| `serialport` | workspace | 同步串口配置 |
| `flume` | 0.11 | mDNS 事件通道 |
| `chrono` | 0.4 | 时间戳生成 |

### 5.2 外部工具/协议

| 协议/工具 | 交互方式 | 说明 |
|-----------|----------|------|
| mDNS/Bonjour | UDP 5353 | 服务发现协议 |
| UDP 广播 | UDP 5006 | 自定义信标协议 |
| ESP32 UART | 串口 115200 | WiFi 配置命令 |

### 5.3 与固件的协议契约

**mDNS TXT 记录字段：**
```
chip=<esp32|esp32s2|esp32s3|esp32c3|esp32c6>
role=<coordinator|aggregator|node>
mac=<AA:BB:CC:DD:EE:FF>
node_id=<0-255>
version=<semver>
tdm_slot=<0-255>
tdm_total=<0-255>
edge_tier=<0-255>
uptime=<seconds>
wasm=<0|1>
ota=<0|1>
csi=<0|1>
name=<friendly_name>
```

**UDP 信标响应格式：**
```
RUVIEW_BEACON|AA:BB:CC:DD:EE:FF|1|0.3.0|esp32s3|coordinator|0|4
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **mDNS 守护进程泄漏**
   - 风险：异常退出时 `ServiceDaemon` 可能未正确停止
   - 位置：行 74-161
   - 缓解：使用 `timeout` 包装任务，但需确保 `drop` 被调用

2. **UDP 广播权限**
   - 风险：某些系统需要 root 权限才能发送广播
   - 位置：行 174-177
   - 缓解：优雅降级，失败时返回空列表

3. **串口竞争**
   - 风险：WiFi 配置时可能被其他进程占用串口
   - 位置：行 430-433
   - 缓解：3 秒超时，但无重试机制

4. **MAC 地址格式不一致**
   - 风险：不同固件版本可能使用不同 MAC 格式（冒号 vs 连字符 vs 无分隔符）
   - 位置：行 51-59
   - 缓解：当前未做标准化处理

### 6.2 边界条件

| 边界 | 处理 | 说明 |
|------|------|------|
| 超时 | 可配置，默认 3000ms | 行 38 |
| mDNS 不可用 | 返回空列表 | 行 79-80, 86-88 |
| UDP 绑定失败 | 返回空列表 | 行 167-171 |
| 无串口 | 尝试回退机制 | 行 325-328 |
| 无效 WiFi 凭证 | 无验证，直接发送 | 行 419-496 |

### 6.3 改进建议

1. **增强错误处理**
   ```rust
   // 建议：区分可恢复和不可恢复错误
   pub enum DiscoveryError {
       MdnsUnavailable,
       PermissionDenied,
       Timeout,
       // ...
   }
   ```

2. **MAC 地址标准化**
   ```rust
   // 建议：统一 MAC 格式用于去重
   impl MacAddress {
       pub fn normalized(&self) -> String {
           // 统一转为 AA:BB:CC:DD:EE:FF 格式
       }
   }
   ```

3. **串口占用检测**
   ```rust
   // 建议：配置前检查串口是否被占用
   pub fn is_port_available(port: &str) -> bool {
       // 尝试以独占模式打开
   }
   ```

4. **WiFi 配置确认机制**
   ```rust
   // 建议：配置后主动扫描确认设备上线
   pub async fn configure_and_verify(...) -> Result<DiscoveredNode, Error> {
       configure_esp32_wifi(...).await?;
       // 等待设备通过 mDNS 上线
       wait_for_node_by_mac(mac, timeout).await
   }
   ```

5. **并发优化**
   ```rust
   // 建议：限制并发 mDNS 查询数量
   use tokio::sync::Semaphore;
   static MDNS_SEMAPHORE: Semaphore = Semaphore::const_new(5);
   ```

6. **测试覆盖**
   - 当前测试仅覆盖信标解析和芯片识别
   - 建议增加：
     - mDNS 事件模拟测试
     - 串口回退路径测试
     - WiFi 配置超时测试

### 6.4 安全考虑

1. **WiFi 密码明文传输**
   - 当前通过串口明文发送密码
   - 建议：使用预共享密钥加密或仅在物理安全环境下使用

2. **UDP 广播暴露**
   - 发现信标可被网络中任何设备响应
   - 建议：添加挑战-响应机制验证设备身份

3. **串口权限**
   - Linux 上访问 `/dev/ttyUSB*` 通常需要 `dialout` 组
   - 建议：文档明确说明权限要求
