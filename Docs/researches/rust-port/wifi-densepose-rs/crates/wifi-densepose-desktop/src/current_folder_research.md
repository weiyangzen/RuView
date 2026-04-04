# wifi-densepose-desktop 代码研究报告

## 目录
- [场景与职责](#场景与职责)
- [功能点目的](#功能点目的)
- [具体技术实现](#具体技术实现)
- [关键代码路径与文件引用](#关键代码路径与文件引用)
- [依赖与外部交互](#依赖与外部交互)
- [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 1.1 定位与作用

`wifi-densepose-desktop` 是 RuView WiFi DensePose 系统的 **Tauri v2 桌面前端应用**，作为整个系统的管理控制台，负责：

1. **ESP32 节点发现与管理**：通过 mDNS 和 UDP 广播发现网络中的 ESP32 CSI 采集节点
2. **固件烧录与 OTA 更新**：支持串口烧录固件以及通过网络进行 OTA 批量更新
3. **设备配置管理**：通过串口配置 WiFi 凭证、NVS 配置项
4. **感知服务器控制**：启动/停止/监控感知服务器进程（`sensing-server`）
5. **WASM 边缘模块管理**：上传、控制、监控 ESP32 上的 WASM 运行时模块

### 1.2 架构角色

```
┌─────────────────────────────────────────────────────────────────┐
│                    wifi-densepose-desktop                       │
│                    (Tauri Desktop App)                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Discovery  │  │    Flash     │  │   Server Management  │  │
│  │   (mDNS/UDP) │  │  (espflash)  │  │  (Child Process)     │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Provision   │  │     OTA      │  │    WASM Management   │  │
│  │ (Serial/NVS) │  │  (HTTP 8032) │  │   (HTTP 8033)        │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────────┐   ┌──────────────┐
│ ESP32 Nodes  │    │  Sensing Server  │   │   Frontend   │
│ (CSI Source) │    │ (Data Processor) │   │  (Web UI)    │
└──────────────┘    └──────────────────┘   └──────────────┘
```

### 1.3 核心状态管理

应用使用 `AppState` 结构体作为 Tauri 托管状态，包含五个子状态：

| 子状态 | 职责 | 并发控制 |
|--------|------|----------|
| `DiscoveryState` | 发现的节点列表、最后发现时间 | `Mutex` |
| `ServerState` | 感知服务器进程状态、PID、端口 | `Mutex` |
| `FlashState` | 固件烧录进度、阶段信息 | `Mutex` |
| `OtaState` | OTA 更新追踪器列表 | `Mutex` |
| `SettingsState` | 应用设置缓存状态 | `Mutex` |

---

## 功能点目的

### 2.1 节点发现 (Discovery)

**目的**：自动发现局域网内的 ESP32 CSI 节点

**实现方式**：
- **mDNS 发现**：监听 `_ruview._udp.local.` 服务类型，解析 TXT 记录获取节点元数据
- **UDP 广播发现**：向 `255.255.255.255:5006` 发送 `RUVIEW_DISCOVER` 信标，接收 `RUVIEW_BEACON` 响应

**关键数据**：
- IP 地址、MAC 地址、节点 ID、固件版本
- 芯片类型（ESP32/ESP32-S2/S3/C3/C6）
- Mesh 角色（Coordinator/Aggregator/Node）
- TDM 时隙信息、能力标志（WASM/OTA/CSI）

### 2.2 固件烧录 (Flash)

**目的**：通过串口将固件二进制文件烧录到 ESP32

**实现方式**：
- 调用外部 `espflash` CLI 工具
- 实时解析 stderr 输出获取进度（连接、擦除、写入、验证阶段）
- 通过 Tauri 事件向前端推送进度更新

**支持的芯片**：ESP32、ESP32-S2、ESP32-S3、ESP32-C3、ESP32-C6

### 2.3 OTA 更新 (OTA)

**目的**：通过网络推送固件到 ESP32 节点

**实现方式**：
- HTTP POST 到 `http://<node_ip>:8032/ota/upload`
- 支持 HMAC-SHA256 签名验证（PSK 预共享密钥）
- 单节点更新 + 批量更新（顺序/并行策略）
- 自动检测节点重启状态

### 2.4 设备配置 (Provision)

**目的**：通过串口配置 ESP32 的 NVS 参数

**实现方式**：
- 自定义二进制协议：`RUVIEW_NVS` 魔术头 + 版本 + 数据大小
- 分块传输（256 字节/块）
- 支持配置项：WiFi 凭证、目标服务器地址、TDM 参数、阈值设置等

### 2.5 感知服务器管理 (Server)

**目的**：管理感知服务器子进程生命周期

**实现方式**：
- 启动：查找二进制文件（配置路径 → 资源目录 → 可执行文件旁 → PATH）
- 停止：先 SIGTERM 优雅终止，超时后 SIGKILL 强制终止
- 监控：通过 `sysinfo` 获取进程内存、CPU 使用率

### 2.6 WASM 模块管理 (WASM)

**目的**：管理 ESP32 上的 WASM 边缘运行时模块

**实现方式**：
- HTTP 与端口 8033 通信
- 支持操作：列出模块、上传模块、启动/停止/卸载/重启模块
- 获取运行时统计信息

---

## 具体技术实现

### 3.1 发现协议详解

#### 3.1.1 mDNS 服务发现

```rust
// 服务类型常量
const MDNS_SERVICE_TYPE: &str = "_ruview._udp.local.";

// 解析的 TXT 记录属性
let chip_str = props.get("chip").map(|v| v.val_str());
let role_str = props.get("role").map(|v| v.val_str());
// 支持属性: chip, role, node_id, version, mac, tdm_slot, tdm_total, 
//           edge_tier, uptime, wasm, ota, csi, name
```

**实现细节**：
- 使用 `mdns-sd` crate 创建服务守护进程
- 在 `spawn_blocking` 中运行阻塞式 mDNS 浏览
- 使用 `flume` 通道接收服务事件
- 超时后自动停止浏览

#### 3.1.2 UDP 信标协议

```rust
// 发现信标
const UDP_DISCOVERY_PORT: u16 = 5006;
const BEACON_MAGIC: &[u8] = b"RUVIEW_BEACON";

// 发送: "RUVIEW_DISCOVER" → 255.255.255.255:5006
// 响应格式: "RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>"
```

### 3.2 固件烧录流程

```rust
// 命令构建
let mut cmd = Command::new("espflash");
cmd.arg("flash");
cmd.args(["--port", &port]);
cmd.args(["--baud", &baud_rate.to_string()]);
cmd.args(["--chip", chip_type]); // optional
cmd.arg("--no-monitor");
cmd.arg(&firmware_path);

// 进度解析（从 stderr）
if line.contains("Connecting") { phase = "connecting"; progress = 5.0; }
else if line.contains("Erasing") { phase = "erasing"; progress = 20.0; }
else if line.contains("Writing") { phase = "writing"; progress = 20.0 + pct * 0.7; }
else if line.contains("Hard resetting") { phase = "verifying"; progress = 95.0; }
```

### 3.3 OTA 协议实现

```rust
// 端点常量
const OTA_PORT: u16 = 8032;
const OTA_PATH: &str = "/ota/upload";
const OTA_TIMEOUT_SECS: u64 = 120;

// 请求构建
type HmacSha256 = Hmac<Sha256>;

// 1. 计算 SHA-256 哈希
let mut hasher = Sha256::new();
hasher.update(&firmware_data);
let firmware_hash = hex::encode(hasher.finalize());

// 2. 计算 HMAC 签名（如果提供 PSK）
let signature = if let Some(ref key) = psk {
    let mut mac = HmacSha256::new_from_slice(key.as_bytes())?;
    mac.update(&firmware_data);
    Some(hex::encode(mac.finalize().into_bytes()))
} else { None };

// 3. 构建 multipart/form-data
let form = Form::new()
    .part("firmware", firmware_part)
    .text("sha256", firmware_hash.clone())
    .text("size", firmware_size.to_string());

// 4. 添加请求头
request = request.header("X-OTA-SHA256", &firmware_hash);
if let Some(ref sig) = signature {
    request = request.header("X-OTA-Signature", sig);
}
```

### 3.4 NVS 配置协议

```rust
// 协议常量
const PROVISION_MAGIC: &[u8] = b"RUVIEW_NVS";
const PROVISION_BAUD: u32 = 115200;
const CHUNK_SIZE: usize = 256;

// 头部结构
#[repr(C, packed)]
struct ProvisionHeader {
    magic: [u8; 10],    // "RUVIEW_NVS"
    version: u8,        // 1
    size: u32,          // NVS 数据大小
}

// 序列化格式（键值对）
// [key_len: u8][key: bytes][value_len: u16 LE][value: bytes]
// 结束标记: [0]
```

**配置项映射**：

| 配置键 | 类型 | 说明 |
|--------|------|------|
| `wifi_ssid` | string | WiFi 网络名称 |
| `wifi_pass` | string | WiFi 密码 |
| `target_ip` | string | 目标服务器 IP |
| `target_port` | u16 | 目标服务器端口 |
| `node_id` | u8 | 节点唯一标识 |
| `tdm_slot` | u8 | TDM 时隙索引 |
| `tdm_total` | u8 | TDM 总时隙数 |
| `presence_th` | u16 |  presence 检测阈值 |
| `fall_th` | u16 | 跌倒检测阈值 |
| `ota_psk` | string | OTA 预共享密钥 |

### 3.5 感知服务器进程管理

```rust
// 二进制查找顺序
fn find_server_binary(app: &AppHandle, custom_path: Option<&str>) -> Result<String, String> {
    // 1. 配置中的自定义路径
    // 2. 应用资源目录: Contents/Resources/bin/sensing-server
    // 3. 可执行文件同级目录
    // 4. 系统 PATH
}

// 启动参数
// --http-port, --ws-port, --udp-port, --bind, --log-level, --source

// 终止流程
// 1. SIGTERM 进程组 (-pid) 和主进程 (pid)
// 2. 等待 500ms
// 3. 检查进程是否仍在运行
// 4. 如仍在运行，发送 SIGKILL
// 5. 等待子进程退出
```

### 3.6 WASM 管理 API

```rust
// 端点常量
const WASM_PORT: u16 = 8033;

// API 端点
GET    /wasm/list          -> Vec<WasmModuleInfo>
POST   /wasm/upload        -> WasmUploadResponse
POST   /wasm/{id}/start    -> 200 OK
POST   /wasm/{id}/stop     -> 200 OK
POST   /wasm/{id}/unload   -> 200 OK
POST   /wasm/{id}/restart  -> 200 OK
GET    /wasm/{id}          -> WasmModuleDetail
GET    /wasm/stats         -> WasmRuntimeStats
GET    /wasm/info          -> WasmSupportInfo
```

---

## 关键代码路径与文件引用

### 4.1 文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/
├── main.rs              # 程序入口
├── lib.rs               # 库入口，Tauri 构建器配置
├── state.rs             # 应用状态管理
├── commands/
│   ├── mod.rs           # 命令模块导出
│   ├── discovery.rs     # 节点发现（mDNS + UDP）
│   ├── flash.rs         # 固件烧录
│   ├── ota.rs           # OTA 更新
│   ├── provision.rs     # NVS 配置
│   ├── server.rs        # 感知服务器管理
│   ├── settings.rs      # 应用设置
│   └── wasm.rs          # WASM 模块管理
└── domain/
    ├── mod.rs           # 领域模块导出
    ├── node.rs          # 节点领域模型
    ├── config.rs        # 配置领域模型
    └── firmware.rs      # 固件领域模型
```

### 4.2 关键类型定义

#### 4.2.1 节点模型 (`domain/node.rs`)

```rust
pub struct DiscoveredNode {
    pub ip: String,
    pub mac: Option<String>,
    pub hostname: Option<String>,
    pub node_id: u8,
    pub firmware_version: Option<String>,
    pub health: HealthStatus,           // Online/Offline/Degraded
    pub last_seen: String,              // RFC3339 格式
    pub chip: Chip,                     // Esp32/Esp32s2/Esp32s3/Esp32c3/Esp32c6
    pub mesh_role: MeshRole,            // Coordinator/Node/Aggregator
    pub discovery_method: DiscoveryMethod, // Mdns/UdpProbe/HttpSweep/Manual
    pub tdm_slot: Option<u8>,
    pub tdm_total: Option<u8>,
    pub edge_tier: Option<u8>,
    pub uptime_secs: Option<u64>,
    pub capabilities: Option<NodeCapabilities>, // wasm/ota/csi
    pub friendly_name: Option<String>,
    pub notes: Option<String>,
}
```

#### 4.2.2 配置模型 (`domain/config.rs`)

```rust
pub struct ProvisioningConfig {
    pub wifi_ssid: Option<String>,
    pub wifi_password: Option<String>,
    pub target_ip: Option<String>,
    pub target_port: Option<u16>,
    pub node_id: Option<u8>,
    pub tdm_slot: Option<u8>,
    pub tdm_total: Option<u8>,
    pub edge_tier: Option<u8>,
    pub presence_thresh: Option<u16>,
    pub fall_thresh: Option<u16>,
    pub vital_window: Option<u16>,
    pub vital_interval_ms: Option<u16>,
    pub top_k_count: Option<u8>,
    pub hop_count: Option<u8>,
    pub channel_list: Option<Vec<u8>>,
    pub dwell_ms: Option<u32>,
    pub power_duty: Option<u8>,
    pub wasm_max_modules: Option<u8>,
    pub wasm_verify: Option<bool>,
    pub ota_psk: Option<String>,
}
```

#### 4.2.3 固件模型 (`domain/firmware.rs`)

```rust
pub struct FirmwareBinary {
    pub path: String,
    pub size_bytes: u64,
    pub version: Option<String>,
    pub chip_type: Option<String>,
}

pub enum FlashPhase {
    Connecting, Erasing, Writing, Verifying, Completed, Failed
}

pub enum OtaPhase {
    Uploading, Rebooting, Verifying, Completed, Failed
}

pub enum OtaStrategy {
    Sequential, TdmSafe, Parallel
}
```

### 4.3 Tauri 命令注册

```rust
// lib.rs 中的命令注册
tauri::Builder::default()
    .plugin(tauri_plugin_shell::init())
    .plugin(tauri_plugin_dialog::init())
    .manage(state::AppState::default())
    .invoke_handler(tauri::generate_handler![
        // Discovery
        discovery::discover_nodes,
        discovery::list_serial_ports,
        discovery::configure_esp32_wifi,
        // Flash
        flash::flash_firmware,
        flash::flash_progress,
        flash::verify_firmware,
        flash::check_espflash,
        flash::supported_chips,
        // OTA
        ota::ota_update,
        ota::batch_ota_update,
        ota::check_ota_endpoint,
        // WASM
        wasm::wasm_list,
        wasm::wasm_upload,
        wasm::wasm_control,
        wasm::wasm_info,
        wasm::wasm_stats,
        wasm::check_wasm_support,
        // Server
        server::start_server,
        server::stop_server,
        server::server_status,
        server::restart_server,
        server::server_logs,
        // Provision
        provision::provision_node,
        provision::read_nvs,
        provision::erase_nvs,
        provision::validate_config,
        provision::generate_mesh_configs,
        // Settings
        settings::get_settings,
        settings::save_settings,
    ])
```

---

## 依赖与外部交互

### 5.1 外部依赖

| Crate | 版本 | 用途 |
|-------|------|------|
| `tauri` | 2 | 桌面应用框架 |
| `tauri-plugin-shell` | 2 | 系统 shell 访问 |
| `tauri-plugin-dialog` | 2 | 文件对话框 |
| `mdns-sd` | 0.11 | mDNS 服务发现 |
| `flume` | 0.11 | 异步通道 |
| `tokio-serial` | 5.4 | 串口通信 |
| `serialport` | workspace | 串口枚举 |
| `reqwest` | 0.12 | HTTP 客户端 |
| `sha2` | 0.10 | SHA-256 哈希 |
| `hmac` | 0.12 | HMAC 签名 |
| `sysinfo` | 0.32 | 进程监控 |
| `regex` | 1.10 | 进度解析 |

### 5.2 外部工具依赖

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| `espflash` | ESP32 固件烧录 | `cargo install espflash` |
| `sensing-server` | 感知服务器 | 随应用打包或 PATH |

### 5.3 网络端口使用

| 端口 | 协议 | 用途 |
|------|------|------|
| 5006 | UDP | 节点发现广播 |
| 8032 | HTTP | OTA 更新端点 |
| 8033 | HTTP | WASM 管理端点 |

### 5.4 串口 VID/PID 白名单

```rust
// CP210x (Silicon Labs)
(0x10C4, 0xEA60) | (0x10C4, 0xEA70)

// CH340/CH341 (QinHeng)
(0x1A86, 0x7523) | (0x1A86, 0x5523)

// FTDI
(0x0403, 0x6001) | (0x0403, 0x6010) | (0x0403, 0x6011) | (0x0403, 0x6014) | (0x0403, 0x6015)

// ESP32-S2/S3 native USB
(0x303A, _)
```

### 5.5 与感知服务器的交互

桌面应用通过子进程方式管理 `sensing-server`：

```rust
// 启动参数映射
ServerConfig {
    http_port: Option<u16>,      // --http-port
    ws_port: Option<u16>,        // --ws-port
    udp_port: Option<u16>,       // --udp-port
    bind_address: Option<String>, // --bind
    log_level: Option<String>,   // --log-level
    source: Option<String>,      // --source (auto/wifi/esp32/simulate)
    server_path: Option<String>, // 自定义二进制路径
}
```

---

## 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 串口兼容性问题

**风险**：`tokio-serial` 在某些 macOS 系统上可能无法枚举串口。

**当前缓解**：实现了 fallback 机制，直接扫描 `/dev/cu.usb*` 设备。

**改进建议**：
- 考虑使用 `serialport` crate 替代 `tokio-serial` 进行枚举
- 添加更多 USB VID/PID 组合支持

#### 6.1.2 OTA 更新超时

**风险**：大固件文件在网络条件差时可能超时（当前 120 秒）。

**当前缓解**：可配置超时时间，支持批量更新策略。

**改进建议**：
- 实现分块上传机制
- 添加断点续传支持

#### 6.1.3 进程终止可靠性

**风险**：SIGTERM/SIGKILL 可能无法终止所有子进程。

**当前缓解**：使用进程组 ID 发送信号，双重检查进程状态。

**改进建议**：
- 使用 `tokio::process` 的 `kill_on_drop` 功能
- 考虑使用进程监控守护进程

#### 6.1.4 NVS 配置大小限制

**风险**：NVS 数据大小被硬编码限制为 4096 字节。

**当前缓解**：验证时检查大小。

**改进建议**：
- 支持分片传输大配置
- 压缩配置数据

### 6.2 边界条件

#### 6.2.1 发现超时

- 默认发现超时：3000ms
- mDNS 和 UDP 发现并发执行
- 任一方式失败不会阻塞整体发现

#### 6.2.2 串口配置重试

- WiFi 配置尝试多种命令格式：
  1. `wifi_config <ssid> <password>`
  2. `wifi <ssid> <password>`
  3. `set ssid <ssid>` + `set password <password>`

#### 6.2.3 批量 OTA 策略

| 策略 | 并发数 | 适用场景 |
|------|--------|----------|
| sequential | 1 | 保守更新，避免网络拥塞 |
| parallel | configurable | 快速更新，网络条件好 |
| tdm_safe | - | 待实现（考虑 TDM 时隙） |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **命令模式重构**：当前命令直接操作状态，建议引入命令总线模式
   ```rust
   // 建议
   pub trait Command {
       type Output;
       async fn execute(&self, ctx: &Context) -> Result<Self::Output, Error>;
   }
   ```

2. **事件溯源**：关键操作（OTA、Flash）应记录事件日志，支持审计和回滚

3. **插件系统**：WASM 管理可抽象为插件接口，支持不同运行时

#### 6.3.2 性能优化

1. **连接池**：当前每次 HTTP 请求新建客户端，应使用连接池
   ```rust
   // 当前
   let client = reqwest::Client::builder()...build()?;
   
   // 建议：在 AppState 中缓存 client
   pub struct AppState {
       http_client: reqwest::Client,
   }
   ```

2. **发现缓存**：节点信息应缓存并增量更新，而非全量重新发现

3. **进度流**：使用 `tokio::sync::broadcast` 替代轮询

#### 6.3.3 可靠性增强

1. **重试机制**：网络操作应实现指数退避重试

2. **健康检查**：定期 ping 发现的节点，更新健康状态

3. **配置验证**：在发送前验证固件文件完整性（magic bytes、checksum）

#### 6.3.4 安全加固

1. **PSK 管理**：当前 PSK 以明文存储在设置中，应考虑使用系统密钥链

2. **签名验证**：OTA 固件应支持 ECDSA 签名而非仅 HMAC

3. **沙箱化**：感知服务器进程应考虑使用 seccomp 沙箱

### 6.4 测试覆盖

当前测试覆盖情况：

| 模块 | 测试类型 | 覆盖度 |
|------|----------|--------|
| state.rs | 单元测试 | 基础状态操作 |
| discovery.rs | 单元测试 | 信标解析、VID/PID 检测 |
| flash.rs | 单元测试 | 进度解析 |
| ota.rs | 单元测试 | HMAC/SHA256 |
| provision.rs | 单元测试 | 序列化/反序列化 |
| server.rs | 单元测试 | 配置结构 |
| settings.rs | 单元测试 | 序列化 |
| wasm.rs | 单元测试 | 数据结构 |

**建议增加**：
- 集成测试（模拟 ESP32 响应）
- 性能测试（大批量 OTA）
- 模糊测试（NVS 解析）

---

## 附录：关键常量汇总

```rust
// 发现
MDNS_SERVICE_TYPE = "_ruview._udp.local."
UDP_DISCOVERY_PORT = 5006
BEACON_MAGIC = b"RUVIEW_BEACON"

// OTA
OTA_PORT = 8032
OTA_PATH = "/ota/upload"
OTA_TIMEOUT_SECS = 120

// WASM
WASM_PORT = 8033
WASM_TIMEOUT_SECS = 30

// 配置
PROVISION_BAUD = 115200
SERIAL_TIMEOUT_MS = 5000
PROVISION_MAGIC = b"RUVIEW_NVS"
CHUNK_SIZE = 256

// Flash
DEFAULT_BAUD = 921600
```

---

*文档生成时间：2026-04-05*
*研究范围：rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src*
