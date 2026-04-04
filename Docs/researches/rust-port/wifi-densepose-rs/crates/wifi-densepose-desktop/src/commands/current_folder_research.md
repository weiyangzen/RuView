# wifi-densepose-desktop Commands 模块研究文档

## 1. 场景与职责

### 1.1 模块定位

`commands` 模块是 RuView WiFi DensePose 桌面应用程序的核心命令处理层，基于 Tauri v2 框架实现。该模块负责将前端 UI 的调用请求转换为底层硬件操作，是连接用户界面与 ESP32 设备生态系统的桥梁。

### 1.2 核心职责

| 职责域 | 描述 |
|--------|------|
| **设备发现** | 通过 mDNS 和 UDP 广播发现网络中的 ESP32 CSI 节点 |
| **固件烧录** | 通过串口使用 espflash 工具烧录固件到 ESP32 |
| **OTA 更新** | 通过 HTTP 向单个或多个节点推送固件更新 |
| **设备配置** | 通过串口配置 ESP32 的 NVS (Non-Volatile Storage) 参数 |
| **WASM 管理** | 管理 ESP32 上运行的 WebAssembly 模块 |
| **感知服务器** | 启动/停止/监控 sensing-server 子进程 |
| **应用设置** | 持久化存储用户配置到本地文件 |

### 1.3 架构上下文

```
┌─────────────────────────────────────────────────────────────────┐
│                    Tauri v2 Desktop App                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  Frontend   │  │  Frontend   │  │      Frontend UI        │  │
│  │  (React)    │◄─┤   (Vue)     │◄─┤     (Any Framework)     │  │
│  └──────┬──────┘  └──────┬──────┘  └─────────────────────────┘  │
│         │                │                                      │
│         └────────────────┘                                      │
│                   │                                             │
│                   ▼ invoke()                                    │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Commands Layer                         │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐ │  │
│  │  │discovery │ │  flash   │ │   ota    │ │  provision   │ │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────────┘ │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐                   │  │
│  │  │   wasm   │ │  server  │ │ settings │                   │  │
│  │  └──────────┘ └──────────┘ └──────────┘                   │  │
│  └──────────────────────────────────────────────────────────┘  │
│                   │                                             │
│         ┌─────────┼─────────┐                                   │
│         ▼         ▼         ▼                                   │
│  ┌──────────┐ ┌────────┐ ┌──────────────┐                      │
│  │  ESP32   │ │ Serial │ │ sensing-server│                      │
│  │  Nodes   │ │  Port  │ │   Process    │                      │
│  └──────────┘ └────────┘ └──────────────┘                      │
└─────────────────────────────────────────────────────────────────┘
```

## 2. 功能点目的

### 2.1 discovery.rs - 设备发现

**目的**: 自动发现局域网内的 ESP32 CSI 节点，支持多种发现机制以提高可靠性。

**关键功能**:
- `discover_nodes`: 主发现命令，并发执行 mDNS 和 UDP 发现
- `list_serial_ports`: 枚举可用串口，识别 ESP32 兼容设备
- `configure_esp32_wifi`: 通过串口配置 ESP32 的 WiFi 凭据

### 2.2 flash.rs - 固件烧录

**目的**: 将固件二进制文件通过串口烧录到 ESP32 设备。

**关键功能**:
- `flash_firmware`: 调用 espflash CLI 进行固件烧录，带进度反馈
- `verify_firmware`: 验证设备上的固件完整性
- `check_espflash`: 检查 espflash 工具是否安装
- `supported_chips`: 返回支持的 ESP32 芯片类型列表

### 2.3 ota.rs - 空中升级

**目的**: 通过网络向已部署的 ESP32 节点推送固件更新，支持批量操作。

**关键功能**:
- `ota_update`: 向单个节点推送 OTA 更新，支持 PSK 签名验证
- `batch_ota_update`: 批量 OTA 更新，支持顺序/并行/TDM-safe 策略
- `check_ota_endpoint`: 检查节点 OTA 端点可用性

### 2.4 provision.rs - 设备配置

**目的**: 通过串口向 ESP32 的 NVS 分区写入配置参数。

**关键功能**:
- `provision_node`: 将配置序列化为 NVS 格式并通过串口写入
- `read_nvs`: 从设备读取当前 NVS 配置
- `erase_nvs`: 擦除 NVS 分区
- `validate_config`: 验证配置有效性
- `generate_mesh_configs`: 为 Mesh 网络生成多节点配置

### 2.5 wasm.rs - WASM 模块管理

**目的**: 管理 ESP32 上运行的 WebAssembly 边缘计算模块。

**关键功能**:
- `wasm_list`: 列出节点上加载的 WASM 模块
- `wasm_upload`: 上传 WASM 模块到节点
- `wasm_control`: 控制模块生命周期 (start/stop/unload/restart)
- `wasm_info`: 获取模块详细信息
- `wasm_stats`: 获取 WASM 运行时统计
- `check_wasm_support`: 检查节点是否支持 WASM

### 2.6 server.rs - 感知服务器管理

**目的**: 管理 sensing-server 子进程的启动、停止和监控。

**关键功能**:
- `start_server`: 启动 sensing-server 进程
- `stop_server`: 停止进程 (SIGTERM -> SIGKILL 优雅降级)
- `server_status`: 获取进程状态和资源使用
- `restart_server`: 重启服务器
- `server_logs`: 获取服务器日志 (预留)

### 2.7 settings.rs - 应用设置

**目的**: 持久化存储和读取应用配置。

**关键功能**:
- `get_settings`: 从磁盘加载设置
- `save_settings`: 保存设置到磁盘

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 发现节点 (DiscoveredNode)

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/node.rs
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DiscoveredNode {
    pub ip: String,
    pub mac: Option<String>,
    pub hostname: Option<String>,
    pub node_id: u8,
    pub firmware_version: Option<String>,
    pub health: HealthStatus,
    pub last_seen: String,
    pub chip: Chip,              // ESP32/ESP32-S2/ESP32-S3/ESP32-C3/ESP32-C6
    pub mesh_role: MeshRole,     // Coordinator/Node/Aggregator
    pub discovery_method: DiscoveryMethod,
    pub tdm_slot: Option<u8>,    // TDM 时隙分配
    pub tdm_total: Option<u8>,
    pub edge_tier: Option<u8>,   // 边缘计算层级
    pub uptime_secs: Option<u64>,
    pub capabilities: Option<NodeCapabilities>, // wasm/ota/csi 支持
    pub friendly_name: Option<String>,
    pub notes: Option<String>,
}
```

#### 3.1.2 配置结构 (ProvisioningConfig)

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/config.rs
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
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
    pub power_duty: Option<u8>,
    pub wasm_max_modules: Option<u8>,
    pub wasm_verify: Option<bool>,
    pub ota_psk: Option<String>,
}
```

#### 3.1.3 应用状态 (AppState)

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/state.rs
pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,
    pub server: Mutex<ServerState>,
    pub flash: Mutex<FlashState>,
    pub ota: Mutex<OtaState>,
    pub settings: Mutex<SettingsState>,
}
```

### 3.2 关键流程

#### 3.2.1 节点发现流程 (mDNS + UDP)

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Frontend   │────►│  discover_nodes  │────►│ discover_via_   │
│             │     │                  │     │ mdns()          │
└─────────────┘     └──────────────────┘     └─────────────────┘
                          │                           │
                          │                    ┌──────┴──────┐
                          │                    ▼             ▼
                          │              ┌─────────┐   ┌──────────┐
                          │              │Service  │   │  UDP     │
                          │              │Daemon   │   │ Broadcast│
                          │              └────┬────┘   └────┬─────┘
                          │                   │             │
                          │              ┌────┴─────────────┘
                          │              ▼
                          │        ┌─────────────────┐
                          │        │ NodeRegistry    │
                          │        │ (deduplicate    │
                          │        │  by MAC)        │
                          │        └────────┬────────┘
                          │                 │
                          ▼                 ▼
                   ┌──────────────────────────────┐
                   │  Update AppState.discovery   │
                   │  Return Vec<DiscoveredNode>  │
                   └──────────────────────────────┘
```

**关键代码路径**:
- `discovery.rs:34-70` - `discover_nodes` 主函数
- `discovery.rs:73-161` - mDNS 发现实现
- `discovery.rs:164-218` - UDP 广播发现实现

#### 3.2.2 固件烧录流程

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Frontend   │────►│ flash_firmware   │────►│ Validate file   │
│             │     │                  │     │ Calculate SHA   │
└─────────────┘     └──────────────────┘     └─────────────────┘
                          │
                          ▼
                   ┌─────────────────┐
                   │ Build espflash  │
                   │ command         │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │ Spawn process   │
                   │ Parse stderr    │────► Emit "flash-progress" events
                   │ for progress    │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │ Wait completion │
                   │ Emit final event│
                   └─────────────────┘
```

**关键代码路径**:
- `flash.rs:21-154` - `flash_firmware` 主函数
- `flash.rs:82-116` - 进度解析和事件发射

#### 3.2.3 OTA 更新流程

```
┌─────────────┐     ┌──────────────────┐
│  Frontend   │────►│   ota_update     │
└─────────────┘     └──────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
 ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
 │ Read file   │   │ SHA-256     │   │ HMAC-SHA256 │
 │             │   │ hash        │   │ (if PSK)    │
 └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
        │                 │                 │
        └─────────────────┴─────────────────┘
                          │
                          ▼
                   ┌─────────────────┐
                   │ Build multipart │
                   │ form-data       │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │ POST to         │
                   │ :8032/ota/upload│
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │ wait_for_reboot │
                   │ Poll /ota/status│
                   └─────────────────┘
```

**关键代码路径**:
- `ota.rs:31-171` - `ota_update` 主函数
- `ota.rs:361-379` - 重启等待逻辑

#### 3.2.4 NVS 配置流程

```
┌─────────────┐     ┌──────────────────┐
│  Frontend   │────►│  provision_node  │
└─────────────┘     └──────────────────┘
                          │
                          ▼
                   ┌─────────────────┐
                   │ Validate config │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │ serialize_nvs_  │
                   │ config()        │
                   │ (key-value TLV) │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │ Open serial     │
                   │ port @ 115200   │
                   └────────┬────────┘
                            │
           ┌────────────────┼────────────────┐
           ▼                ▼                ▼
    ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
    │ Send magic  │  │ Send data   │  │ Send SHA    │
    │ + header    │  │ chunks      │  │ checksum    │
    └─────────────┘  └─────────────┘  └─────────────┘
                                           │
                                           ▼
                                    ┌─────────────┐
                                    │ Wait OK/ERR │
                                    │ response    │
                                    └─────────────┘
```

**关键代码路径**:
- `provision.rs:30-117` - `provision_node` 主函数
- `provision.rs:249-342` - NVS 序列化实现
- `provision.rs:345-423` - NVS 反序列化实现

### 3.3 通信协议

#### 3.3.1 mDNS 服务发现

- **服务类型**: `_ruview._udp.local.`
- **属性字段**:
  - `chip`: esp32/esp32s2/esp32s3/esp32c3/esp32c6
  - `role`: coordinator/aggregator/node
  - `mac`: 设备 MAC 地址
  - `node_id`: 节点 ID
  - `version`: 固件版本
  - `tdm_slot`/`tdm_total`: TDM 配置
  - `edge_tier`: 边缘层级
  - `uptime`: 运行时间
  - `wasm`/`ota`/`csi`: 能力标志

#### 3.3.2 UDP 发现协议

- **广播端口**: 5006
- **发现信标**: `RUVIEW_DISCOVER`
- **响应格式**: `RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>`

#### 3.3.3 OTA 协议

- **端口**: 8032
- **端点**: `POST /ota/upload`
- **请求**: `multipart/form-data`
  - `firmware`: 固件文件
  - `sha256`: 固件哈希
  - `size`: 文件大小
- **头部**:
  - `X-OTA-SHA256`: 固件哈希
  - `X-OTA-Signature`: HMAC-SHA256 签名 (可选)

#### 3.3.4 WASM 管理协议

- **端口**: 8033
- **端点**:
  - `GET /wasm/list`: 列出模块
  - `POST /wasm/upload`: 上传模块
  - `POST /wasm/{id}/{action}`: 控制模块 (start/stop/unload/restart)
  - `GET /wasm/{id}`: 模块详情
  - `GET /wasm/stats`: 运行时统计
  - `GET /wasm/info`: 运行时信息

#### 3.3.5 NVS 配置协议

- **串口波特率**: 115200
- **Magic Bytes**: `RUVIEW_NVS`
- **数据格式**: TLV (Type-Length-Value)
  - Key length: 1 byte
  - Key: variable
  - Value length: 2 bytes (little-endian)
  - Value: variable
- **结束标记**: 0x00

### 3.4 命令注册

所有命令通过 `lib.rs` 注册到 Tauri 运行时：

```rust
// File: rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/lib.rs:12-49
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

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/
├── commands/
│   ├── mod.rs           # 模块导出
│   ├── discovery.rs     # 540 lines - 设备发现
│   ├── flash.rs         # 357 lines - 固件烧录
│   ├── ota.rs           # 448 lines - OTA 更新
│   ├── provision.rs     # 507 lines - 设备配置
│   ├── server.rs        # 403 lines - 服务器管理
│   ├── settings.rs      # 101 lines - 应用设置
│   └── wasm.rs          # 377 lines - WASM 管理
├── domain/
│   ├── mod.rs
│   ├── node.rs          # 133 lines - 节点领域模型
│   ├── config.rs        # 89 lines - 配置领域模型
│   └── firmware.rs      # 77 lines - 固件领域模型
├── state.rs             # 207 lines - 应用状态管理
├── lib.rs               # 52 lines - 库入口
└── main.rs              # 8 lines - 应用入口
```

### 4.2 关键代码位置索引

| 功能 | 文件 | 行号范围 |
|------|------|----------|
| mDNS 发现 | discovery.rs | 73-161 |
| UDP 发现 | discovery.rs | 164-218 |
| 信标解析 | discovery.rs | 222-273 |
| 串口列表 | discovery.rs | 278-335 |
| WiFi 配置 | discovery.rs | 419-497 |
| 固件烧录 | flash.rs | 21-154 |
| 进度解析 | flash.rs | 82-116 |
| OTA 单节点 | ota.rs | 31-171 |
| OTA 批量 | ota.rs | 180-314 |
| 重启等待 | ota.rs | 361-379 |
| NVS 配置 | provision.rs | 30-117 |
| NVS 读取 | provision.rs | 121-160 |
| NVS 擦除 | provision.rs | 164-197 |
| NVS 序列化 | provision.rs | 249-342 |
| NVS 反序列化 | provision.rs | 345-423 |
| Mesh 配置生成 | provision.rs | 221-245 |
| 服务器启动 | server.rs | 74-144 |
| 服务器停止 | server.rs | 150-245 |
| 进程信号处理 | server.rs | 170-178, 195-202 |
| WASM 上传 | wasm.rs | 46-125 |
| WASM 控制 | wasm.rs | 135-178 |
| 设置加载 | settings.rs | 52-66 |
| 设置保存 | settings.rs | 70-80 |

### 4.3 测试覆盖

每个命令模块都包含单元测试：

| 模块 | 测试内容 | 位置 |
|------|----------|------|
| discovery | 信标解析、ESP32 兼容性检测 | 509-539 |
| flash | 进度百分比解析、芯片信息 | 334-356 |
| ota | HMAC 签名、SHA-256 哈希 | 424-447 |
| provision | 序列化/反序列化、配置验证、协议头 | 462-506 |
| server | 服务器配置 | 384-402 |
| settings | 默认设置、序列化 | 82-100 |
| wasm | WASM 魔数、模块信息 | 346-376 |

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| tauri | 2 | 桌面应用框架 |
| tauri-plugin-shell | 2 | 系统 shell 访问 |
| tauri-plugin-dialog | 2 | 文件对话框 |
| tokio | workspace | 异步运行时 |
| serde | workspace | 序列化 |
| mdns-sd | 0.11 | mDNS 服务发现 |
| tokio-serial | 5.4 | 串口通信 |
| serialport | workspace | 串口配置 |
| reqwest | 0.12 | HTTP 客户端 |
| sha2 | 0.10 | SHA-256 哈希 |
| hmac | 0.12 | HMAC-SHA256 签名 |
| sysinfo | 0.32 | 系统进程信息 |
| futures | 0.3 | 异步工具 |
| chrono | 0.4 | 时间处理 |
| tracing | 0.1 | 日志记录 |
| hex | 0.4 | 十六进制编码 |
| regex | 1.10 | 正则表达式 |
| libc | 0.2 | Unix 信号 (Unix only) |

### 5.2 外部工具依赖

| 工具 | 用途 | 检查方式 |
|------|------|----------|
| espflash | 固件烧录 | `flash::check_espflash()` |
| sensing-server | 感知服务器 | `server::find_server_binary()` |

### 5.3 硬件交互

| 硬件 | 接口 | 协议 |
|------|------|------|
| ESP32 | USB 串口 | 115200 baud, 自定义 NVS 协议 |
| ESP32 | 网络 (WiFi) | HTTP (OTA: 8032, WASM: 8033) |
| ESP32 | mDNS | UDP 5353 |
| ESP32 | 广播发现 | UDP 5006 |

### 5.4 进程交互

`sensing-server` 子进程管理：
- 启动: `std::process::Command::spawn()`
- 停止: SIGTERM -> 等待 500ms -> SIGKILL (如果需要)
- 监控: `sysinfo::System` 查询进程状态

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 位置 | 描述 | 建议 |
|------|------|------|------|
| PSK 明文存储 | settings.rs:14 | OTA PSK 以明文存储在设置文件 | 使用系统密钥链存储敏感凭证 |
| 串口命令注入 | discovery.rs:439-443 | WiFi 配置命令直接拼接用户输入 | 对 ssid/password 进行输入验证和转义 |
| 无签名验证 | wasm.rs:63-65 | WASM 魔数检查但无加密签名验证 | 添加可选的 WASM 签名验证 |

#### 6.1.2 可靠性风险

| 风险 | 位置 | 描述 | 建议 |
|------|------|------|------|
| 进程僵死 | server.rs | SIGTERM 后进程可能变成僵尸进程 | 添加更完善的进程监控和清理 |
| 串口并发 | provision.rs | 无串口访问锁，多命令可能冲突 | 添加串口互斥锁 |
| UDP 广播受限 | discovery.rs | 某些网络环境可能阻止 UDP 广播 | 增加 TCP 回退机制 |
| 超时硬编码 | ota.rs:18 | OTA 超时 120 秒固定 | 根据固件大小动态计算超时 |

#### 6.1.3 兼容性风险

| 风险 | 位置 | 描述 | 建议 |
|------|------|------|------|
| Windows 信号 | server.rs:170-178 | Unix 信号在 Windows 上不可用 | 使用跨平台进程管理库 |
| 串口回退 | discovery.rs:338-391 | macOS/Linux 回退实现不一致 | 统一回退逻辑 |
| espflash 依赖 | flash.rs:50 | 依赖外部 espflash 二进制 | 考虑捆绑 espflash 或提供安装引导 |

### 6.2 边界条件

#### 6.2.1 数据边界

| 边界 | 限制 | 位置 |
|------|------|------|
| NVS 数据大小 | 最大 4096 字节 | provision.rs:145-147 |
| Mesh 节点数 | 1-32 | provision.rs:225 |
| TDM 时隙 | slot < total | domain/config.rs:35-42 |
| 功率占空比 | 10-100 | domain/config.rs:52-59 |
| 信道列表长度 | 必须等于 hop_count | domain/config.rs:43-51 |

#### 6.2.2 网络边界

| 边界 | 描述 |
|------|------|
| mDNS 超时 | 默认 3 秒可配置 |
| UDP 广播范围 | 仅限于本地子网 (255.255.255.255) |
| OTA 并发 | 默认 1，最大建议 5 |
| HTTP 超时 | OTA 120s, WASM 30s, 检查 5s |

### 6.3 改进建议

#### 6.3.1 架构改进

1. **命令队列化**
   - 当前: 命令直接执行，无队列管理
   - 建议: 实现命令队列，支持取消、重试、优先级

2. **事件流优化**
   - 当前: 使用 Tauri 事件发射进度
   - 建议: 考虑使用 Server-Sent Events 或 WebSocket 提供更丰富的实时更新

3. **状态持久化**
   - 当前: 状态仅存内存
   - 建议: 关键操作日志持久化，支持崩溃恢复

#### 6.3.2 安全改进

1. **凭证管理**
   ```rust
   // 建议: 使用 keyring  crate 访问系统密钥链
   pub fn get_stored_psk() -> Result<Option<String>, Box<dyn std::error::Error>> {
       let entry = keyring::Entry::new("ruview", "ota_psk")?;
       match entry.get_password() {
           Ok(psk) => Ok(Some(psk)),
           Err(keyring::Error::NoEntry) => Ok(None),
           Err(e) => Err(e.into()),
       }
   }
   ```

2. **WASM 签名验证**
   - 在 `wasm_upload` 中添加可选的签名验证步骤
   - 支持 ED25519 或 RSA 签名

3. **命令白名单**
   - 对串口命令进行白名单过滤
   - 防止固件级别的命令注入

#### 6.3.3 可靠性改进

1. **断点续传**
   - OTA 更新支持断点续传
   - 记录已传输偏移量，失败后可恢复

2. **健康检查**
   - 定期 ping 已发现节点
   - 自动标记离线设备

3. **配置版本控制**
   - NVS 配置添加版本号
   - 支持配置迁移和兼容性检查

#### 6.3.4 性能优化

1. **并行发现优化**
   - 当前 mDNS 使用 spawn_blocking
   - 考虑使用原生异步 mDNS 库

2. **批处理优化**
   - `batch_ota_update` 当前使用 futures::future::join_all
   - 建议实现背压机制防止内存爆炸

3. **缓存策略**
   - 缓存节点能力信息
   - 减少重复的 `check_wasm_support` 调用

### 6.4 测试建议

1. **集成测试缺失**
   - 当前仅有单元测试
   - 建议添加:
     - 模拟 ESP32 设备的集成测试
     - 串口通信端到端测试
     - OTA 流程完整测试

2. **Mock 实现**
   ```rust
   // 建议: 为硬件依赖创建 trait 和 mock
   #[cfg(test)]
   mockall::mock! {
       pub SerialPort {}
       #[async_trait]
       impl SerialPortTrait for SerialPort {
           async fn write(&mut self, data: &[u8]) -> Result<(), SerialError>;
           async fn read(&mut self, buf: &mut [u8]) -> Result<usize, SerialError>;
       }
   }
   ```

3. **性能基准**
   - 添加 OTA 传输速度基准测试
   - 批量操作并发性能测试

---

*文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/commands/*
*代码版本: 基于当前工作目录状态*
