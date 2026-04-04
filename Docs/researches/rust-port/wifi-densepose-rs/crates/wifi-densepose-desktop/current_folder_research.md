# wifi-densepose-desktop 深度研究文档

**研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop`  
**研究执行器**: kimi (k2p5)  
**生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 项目定位

`wifi-densepose-desktop` 是 RuView WiFi DensePose 系统的 **Tauri v2 桌面前端应用**，作为整个系统的图形化管理界面。它是连接用户与底层 ESP32 CSI 节点网络的桥梁，提供设备发现、固件管理、配置下发、数据可视化等核心功能。

### 1.2 核心职责

| 职责域 | 描述 |
|--------|------|
| **节点发现** | 通过 mDNS + UDP 广播发现局域网内的 ESP32 CSI 节点 |
| **设备管理** | 串口枚举、WiFi 配置、NVS 配置读写与擦除 |
| **固件管理** | 通过 espflash 烧录固件、OTA 批量更新 |
| **边缘计算** | WASM 模块上传、控制、状态监控 |
| **感知服务** | 启动/停止/监控 sensing-server 子进程 |
| **网格配置** | 批量生成多节点 TDM 时隙配置 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                    RuView Desktop (本 crate)                 │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐ │
│  │  React  │  │  Tauri  │  │  Rust   │  │  Sensing Server │ │
│  │   UI    │◄─┤ Commands├─►│ Backend │  │  (子进程管理)    │ │
│  └─────────┘  └─────────┘  └─────────┘  └─────────────────┘ │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP / Serial
┌──────────────────────────▼──────────────────────────────────┐
│                    ESP32 CSI 节点网络                         │
│         (WiFi CSI 数据采集 + 边缘推理 + OTA 更新)              │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能模块总览

| 模块 | 源文件 | 核心功能 |
|------|--------|----------|
| Discovery | `commands/discovery.rs` | 节点发现、串口枚举、WiFi 配置 |
| Flash | `commands/flash.rs` | 固件烧录、进度追踪、芯片检测 |
| OTA | `commands/ota.rs` | 空中升级、批量更新、签名验证 |
| WASM | `commands/wasm.rs` | 边缘模块管理、运行时统计 |
| Server | `commands/server.rs` | 感知服务进程生命周期管理 |
| Provision | `commands/provision.rs` | NVS 配置序列化/反序列化、批量配置生成 |
| Settings | `commands/settings.rs` | 应用设置持久化 |

### 2.2 各功能点详细说明

#### 2.2.1 节点发现 (`discover_nodes`)

**目的**: 自动发现局域网内的所有 ESP32 CSI 节点。

**实现策略**:
1. **mDNS 发现**: 监听 `_ruview._udp.local.` 服务类型，解析 TXT 记录获取节点元数据
2. **UDP 广播**: 向 `255.255.255.255:5006` 发送 `RUVIEW_DISCOVER` 信标，等待节点响应
3. **MAC 去重**: 使用 `NodeRegistry` 按 MAC 地址合并两种发现方式的结果

**响应格式**:
```
RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>
```

#### 2.2.2 固件烧录 (`flash_firmware`)

**目的**: 通过串口将固件二进制文件烧录到 ESP32。

**技术实现**:
- 调用外部 `espflash` CLI 工具（要求用户预先安装）
- 通过正则表达式解析 espflash 的 stderr 输出获取进度
- 支持芯片类型自动检测和指定（esp32/esp32s2/esp32s3/esp32c3/esp32c6）
- 默认波特率 921600，支持自定义

**进度事件**:
- `connecting` → `erasing` → `writing` → `verifying` → `completed`

#### 2.2.3 OTA 更新 (`ota_update` / `batch_ota_update`)

**目的**: 通过网络向已部署节点推送固件更新。

**协议细节**:
- 端口号: `8032`
- 端点: `POST /ota/upload`
- 安全: 支持 HMAC-SHA256 签名验证（可选 PSK）
- 请求头: `X-OTA-SHA256`, `X-OTA-Signature`
- 批量策略: Sequential（顺序）/ Parallel（并行，带信号量控制）/ TdmSafe（预留）

**批量更新流程**:
```
1. 计算所有节点的固件哈希
2. 根据策略选择执行方式
3. 并行/顺序执行上传
4. 等待节点重启确认（轮询 /ota/status）
5. 返回批量结果统计
```

#### 2.2.4 WASM 边缘模块管理

**目的**: 管理部署在 ESP32 上的 WebAssembly 边缘计算模块。

**API 端点** (端口 8033):
- `GET /wasm/list` - 列出模块
- `POST /wasm/upload` - 上传模块（自动验证 magic bytes `\0asm`）
- `POST /wasm/{id}/{action}` - 控制模块（start/stop/unload/restart）
- `GET /wasm/{id}` - 模块详情
- `GET /wasm/stats` - 运行时统计

#### 2.2.5 感知服务管理 (`start_server` / `stop_server`)

**目的**: 管理 `wifi-densepose-sensing-server` 子进程的生命周期。

**进程查找顺序**:
1. 用户指定的自定义路径
2. Tauri 应用资源目录 (`Contents/Resources/bin/`)
3. 可执行文件同级目录
4. 系统 PATH

**进程终止策略**:
- 首先发送 SIGTERM（Unix）
- 等待 500ms
- 如仍在运行，发送 SIGKILL
- 使用 `sysinfo` crate 验证进程状态

#### 2.2.6 NVS 配置管理 (`provision_node`)

**目的**: 通过串口向 ESP32 写入非易失性存储配置。

**协议格式**:
```
[Magic: 10 bytes "RUVIEW_NVS"]
[Version: 1 byte]
[Size: 4 bytes LE]
[ACK: 等待 "ACK\n"]
[Data: 分 256 字节块发送]
[Checksum: SHA-256 前 8 字节]
```

**配置字段**:
- WiFi: `wifi_ssid`, `wifi_pass`
- 网络: `target_ip`, `target_port`, `node_id`
- TDM: `tdm_slot`, `tdm_total`
- 阈值: `presence_th`, `fall_th`, `vital_win`
- 通道: `channels`, `hop_count`
- WASM: `wasm_max`, `wasm_verify`
- OTA: `ota_psk`

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 应用状态 (`AppState`)

```rust
pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,  // 节点发现状态
    pub server: Mutex<ServerState>,        // 感知服务进程状态
    pub flash: Mutex<FlashState>,          // 烧录进度状态
    pub ota: Mutex<OtaState>,              // OTA 更新追踪
    pub settings: Mutex<SettingsState>,    // 设置缓存状态
}
```

**设计要点**:
- 使用 `Mutex` 保证线程安全
- 由 Tauri 的 State 管理器统一管理
- `reset()` 方法用于优雅清理（包括终止子进程）

#### 3.1.2 发现节点 (`DiscoveredNode`)

```rust
pub struct DiscoveredNode {
    pub ip: String,
    pub mac: Option<String>,
    pub hostname: Option<String>,
    pub node_id: u8,
    pub firmware_version: Option<String>,
    pub health: HealthStatus,           // Online/Offline/Degraded
    pub last_seen: String,              // RFC3339 格式
    pub chip: Chip,                     // ESP32 变体
    pub mesh_role: MeshRole,            // Coordinator/Node/Aggregator
    pub discovery_method: DiscoveryMethod,
    pub tdm_slot: Option<u8>,
    pub tdm_total: Option<u8>,
    pub edge_tier: Option<u8>,
    pub uptime_secs: Option<u64>,
    pub capabilities: Option<NodeCapabilities>,  // wasm/ota/csi
}
```

#### 3.1.3 配置结构 (`ProvisioningConfig`)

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
    pub power_duty: Option<u8>,          // 10-100 范围验证
    pub wasm_max_modules: Option<u8>,
    pub wasm_verify: Option<bool>,
    pub ota_psk: Option<String>,
}
```

### 3.2 关键流程

#### 3.2.1 节点发现流程

```
┌──────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Frontend   │     │  Tauri Command  │     │   Network Layer │
└──────┬───────┘     └────────┬────────┘     └────────┬────────┘
       │                      │                       │
       │ invoke("discover")   │                       │
       │─────────────────────►│                       │
       │                      │ spawn_blocking        │
       │                      │──────────────────────►│
       │                      │                       │
       │                      │  ┌─────────────────┐  │
       │                      │  │ mDNS Browser    │  │
       │                      │  │ UDP Broadcast   │  │
       │                      │  │ Timeout: 3s     │  │
       │                      │  └─────────────────┘  │
       │                      │                       │
       │                      │◄──────────────────────│
       │                      │ merge by MAC          │
       │                      │                       │
       │◄─────────────────────│ Vec<DiscoveredNode>   │
       │                      │                       │
```

#### 3.2.2 OTA 单节点更新流程

```
1. 读取固件文件 → Vec<u8>
2. 计算 SHA-256 哈希
3. 如有 PSK，计算 HMAC-SHA256 签名
4. 构建 multipart/form-data
5. POST http://{node_ip}:8032/ota/upload
6. 等待 HTTP 响应
7. 轮询 /ota/status 等待节点重启（最多 30s）
8. 返回 OtaResult
```

#### 3.2.3 批量 OTA 并行策略

```rust
let semaphore = Arc::new(tokio::sync::Semaphore::new(max_concurrent));

let tasks: Vec<_> = node_ips.into_iter().map(|ip| {
    let sem = semaphore.clone();
    async move {
        let _permit = sem.acquire().await.unwrap();  // 获取许可
        ota_update(...).await  // 执行更新
    }
}).collect();

futures::future::join_all(tasks).await;  // 等待全部完成
```

### 3.3 通信协议

#### 3.3.1 mDNS 服务发现

- **服务类型**: `_ruview._udp.local.`
- **解析属性**:
  - `chip`: esp32/esp32s2/esp32s3/esp32c3/esp32c6
  - `role`: coordinator/node/aggregator
  - `node_id`: 数字 ID
  - `version`: 固件版本
  - `mac`: MAC 地址
  - `tdm_slot`, `tdm_total`: TDM 配置
  - `wasm`, `ota`, `csi`: 能力标志 (0/1)

#### 3.3.2 UDP 发现信标

- **端口**: 5006
- **请求**: `RUVIEW_DISCOVER`
- **响应格式**: `RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>`

#### 3.3.3 OTA HTTP API

```
POST /ota/upload
Content-Type: multipart/form-data
X-OTA-SHA256: <sha256_hash>
X-OTA-Signature: <hmac_signature>  (optional)

Body:
  - firmware: <binary_data>
  - sha256: <hash_string>
  - size: <file_size>

Response:
  200 OK: {"status": "ok", "message": "..."}
  401 Unauthorized: PSK 验证失败
```

#### 3.3.4 WASM HTTP API

```
GET    /wasm/list          → [{"id": "...", "name": "...", ...}]
POST   /wasm/upload        → {"module_id": "..."}
POST   /wasm/{id}/start    → 200 OK
POST   /wasm/{id}/stop     → 200 OK
POST   /wasm/{id}/unload   → 200 OK
GET    /wasm/{id}          → 模块详情
GET    /wasm/stats         → 运行时统计
```

### 3.4 命令清单

| 命令 | 模块 | 参数 | 返回值 |
|------|------|------|--------|
| `discover_nodes` | discovery | `timeout_ms?: u64` | `Vec<DiscoveredNode>` |
| `list_serial_ports` | discovery | - | `Vec<SerialPortInfo>` |
| `configure_esp32_wifi` | discovery | `port, ssid, password` | `String` |
| `flash_firmware` | flash | `port, firmware_path, chip?, baud?` | `FlashResult` |
| `flash_progress` | flash | - | `FlashProgress` |
| `verify_firmware` | flash | `port, firmware_path, chip?` | `VerifyResult` |
| `check_espflash` | flash | - | `EspflashInfo` |
| `supported_chips` | flash | - | `Vec<ChipInfo>` |
| `ota_update` | ota | `node_ip, firmware_path, psk?` | `OtaResult` |
| `batch_ota_update` | ota | `node_ips, firmware_path, psk?, strategy?, max_concurrent?` | `BatchOtaResult` |
| `check_ota_endpoint` | ota | `node_ip` | `OtaEndpointInfo` |
| `wasm_list` | wasm | `node_ip` | `Vec<WasmModuleInfo>` |
| `wasm_upload` | wasm | `node_ip, wasm_path, module_name?, auto_start?` | `WasmUploadResult` |
| `wasm_control` | wasm | `node_ip, module_id, action` | `WasmControlResult` |
| `wasm_info` | wasm | `node_ip, module_id` | `WasmModuleDetail` |
| `wasm_stats` | wasm | `node_ip` | `WasmRuntimeStats` |
| `check_wasm_support` | wasm | `node_ip` | `WasmSupportInfo` |
| `start_server` | server | `config: ServerConfig` | `ServerStartResult` |
| `stop_server` | server | - | `()` |
| `server_status` | server | - | `ServerStatusResponse` |
| `restart_server` | server | `config?: ServerConfig` | `ServerStartResult` |
| `server_logs` | server | `lines?: usize` | `ServerLogsResponse` |
| `provision_node` | provision | `port, config: ProvisioningConfig` | `ProvisionResult` |
| `read_nvs` | provision | `port` | `ProvisioningConfig` |
| `erase_nvs` | provision | `port` | `ProvisionResult` |
| `validate_config` | provision | `config: ProvisioningConfig` | `ValidationResult` |
| `generate_mesh_configs` | provision | `base_config, node_count: u8` | `Vec<MeshNodeConfig>` |
| `get_settings` | settings | - | `Option<AppSettings>` |
| `save_settings` | settings | `settings: AppSettings` | `()` |

---

## 4. 关键代码路径与文件引用

### 4.1 目录结构

```
wifi-densepose-desktop/
├── Cargo.toml              # crate 配置
├── tauri.conf.json         # Tauri 应用配置
├── build.rs                # 构建脚本（tauri-build）
├── capabilities/
│   └── default.json        # 权限配置
├── src/
│   ├── main.rs             # 入口（调用 lib::run）
│   ├── lib.rs              # 库入口，命令注册
│   ├── state.rs            # 全局状态定义
│   ├── commands/
│   │   ├── mod.rs          # 模块声明
│   │   ├── discovery.rs    # 节点发现（540 行）
│   │   ├── flash.rs        # 固件烧录（357 行）
│   │   ├── ota.rs          # OTA 更新（448 行）
│   │   ├── wasm.rs         # WASM 管理（377 行）
│   │   ├── server.rs       # 服务管理（403 行）
│   │   ├── provision.rs    # 配置下发（507 行）
│   │   └── settings.rs     # 设置管理（101 行）
│   └── domain/
│       ├── mod.rs
│       ├── node.rs         # 节点领域模型（133 行）
│       ├── config.rs       # 配置领域模型（89 行）
│       └── firmware.rs     # 固件领域模型（77 行）
├── tests/
│   └── api_integration.rs  # 集成测试（420 行）
├── ui/                     # React + TypeScript 前端
│   ├── package.json
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx         # 主应用组件
│   │   ├── types.ts        # TypeScript 类型定义
│   │   ├── design-system.css
│   │   ├── hooks/
│   │   │   ├── useNodes.ts # 节点管理 Hook
│   │   │   └── useServer.ts # 服务管理 Hook
│   │   ├── components/
│   │   │   ├── NodeCard.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── StatusBadge.tsx
│   │   └── pages/
│   │       ├── Dashboard.tsx
│   │       ├── NetworkDiscovery.tsx
│   │       ├── FlashFirmware.tsx
│   │       ├── OtaUpdate.tsx
│   │       ├── MeshView.tsx
│   │       ├── EdgeModules.tsx
│   │       ├── Sensing.tsx
│   │       └── Settings.tsx
│   └── ...
└── gen/schemas/            # Tauri 生成的 schema
    ├── capabilities.json
    └── ...
```

### 4.2 核心代码路径索引

| 功能 | 文件 | 关键函数/结构 |
|------|------|---------------|
| 状态管理 | `src/state.rs` | `AppState`, `ServerState`, `FlashState`, `OtaState` |
| 命令注册 | `src/lib.rs` | `tauri::generate_handler!` |
| mDNS 发现 | `src/commands/discovery.rs:73-161` | `discover_via_mdns()` |
| UDP 发现 | `src/commands/discovery.rs:164-218` | `discover_via_udp()` |
| 信标解析 | `src/commands/discovery.rs:222-273` | `parse_beacon_response()` |
| 串口检测 | `src/commands/discovery.rs:277-335` | `list_serial_ports()` |
| ESP32 兼容检测 | `src/commands/discovery.rs:394-412` | `is_esp32_compatible()` |
| WiFi 配置 | `src/commands/discovery.rs:419-497` | `configure_esp32_wifi()` |
| 固件烧录 | `src/commands/flash.rs:21-154` | `flash_firmware()` |
| 进度解析 | `src/commands/flash.rs:273-279` | `parse_progress_percentage()` |
| SHA-256 计算 | `src/commands/flash.rs:249-270` | `calculate_sha256()` |
| OTA 单节点 | `src/commands/ota.rs:31-171` | `ota_update()` |
| OTA 批量 | `src/commands/ota.rs:180-314` | `batch_ota_update()` |
| 重启等待 | `src/commands/ota.rs:361-379` | `wait_for_reboot()` |
| HMAC 签名 | `src/commands/ota.rs:63-70` | HMAC-SHA256 计算 |
| WASM 上传 | `src/commands/wasm.rs:46-125` | `wasm_upload()` |
| WASM 控制 | `src/commands/wasm.rs:135-178` | `wasm_control()` |
| 服务启动 | `src/commands/server.rs:74-144` | `start_server()` |
| 服务停止 | `src/commands/server.rs:150-245` | `stop_server()` |
| 服务查找 | `src/commands/server.rs:19-64` | `find_server_binary()` |
| 配置序列化 | `src/commands/provision.rs:249-342` | `serialize_nvs_config()` |
| 配置反序列化 | `src/commands/provision.rs:345-423` | `deserialize_nvs_config()` |
| 配置验证 | `src/domain/config.rs:34-61` | `ProvisioningConfig::validate()` |
| 网格配置生成 | `src/commands/provision.rs:221-245` | `generate_mesh_configs()` |
| 设置读写 | `src/commands/settings.rs:52-80` | `get_settings()`, `save_settings()` |

### 4.3 前端关键路径

| 功能 | 文件 | 关键导出 |
|------|------|----------|
| 类型定义 | `ui/src/types.ts` | `Node`, `FlashProgress`, `OtaSession`, `WasmModule`, `ServerConfig` |
| 节点 Hook | `ui/src/hooks/useNodes.ts` | `useNodes()` - 自动轮询节点发现 |
| 服务 Hook | `ui/src/hooks/useServer.ts` | `useServer()` - 服务状态管理 |

---

## 5. 依赖与外部交互

### 5.1 Rust 依赖分析

#### 5.1.1 Tauri 生态

| Crate | 版本 | 用途 |
|-------|------|------|
| `tauri` | 2.x | 核心框架 |
| `tauri-build` | 2.x | 构建支持 |
| `tauri-plugin-shell` | 2.x | 执行外部命令（espflash） |
| `tauri-plugin-dialog` | 2.x | 文件选择对话框 |

#### 5.1.2 异步与网络

| Crate | 版本 | 用途 |
|-------|------|------|
| `tokio` | workspace | 异步运行时 |
| `reqwest` | 0.12 | HTTP 客户端（OTA/WASM） |
| `futures` | 0.3 | 异步工具（批量 OTA join_all） |

#### 5.1.3 发现与通信

| Crate | 版本 | 用途 |
|-------|------|------|
| `mdns-sd` | 0.11 | mDNS 服务发现 |
| `flume` | 0.11 | 通道（mDNS 事件接收） |
| `tokio-serial` | 5.4 | 串口通信 |
| `serialport` | workspace | 串口枚举（与 tokio-serial 配合） |

#### 5.1.4 加密与安全

| Crate | 版本 | 用途 |
|-------|------|------|
| `sha2` | 0.10 | SHA-256 哈希（固件验证） |
| `hmac` | 0.12 | HMAC-SHA256（OTA 签名） |
| `hex` | 0.4 | 十六进制编码 |

#### 5.1.5 系统与进程

| Crate | 版本 | 用途 |
|-------|------|------|
| `sysinfo` | 0.32 | 进程状态查询（PID 验证） |
| `libc` | 0.2 | Unix 信号（SIGTERM/SIGKILL） |
| `regex` | 1.10 | 解析 espflash 输出 |

#### 5.1.6 序列化与工具

| Crate | 版本 | 用途 |
|-------|------|------|
| `serde` / `serde_json` | workspace | JSON 序列化 |
| `chrono` | 0.4 | 时间戳（RFC3339） |
| `uuid` | 1.0 | 会话 ID 生成 |
| `thiserror` | workspace | 错误处理 |
| `tracing` | 0.1 | 日志记录 |

### 5.2 外部工具依赖

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| `espflash` | ESP32 固件烧录 | `cargo install espflash` |
| `sensing-server` | 感知服务二进制 | 随应用打包或独立构建 |

### 5.3 前端依赖

| 包 | 版本 | 用途 |
|----|------|------|
| `@tauri-apps/api` | ^2.0.0 | Tauri 前端 API |
| `@tauri-apps/plugin-dialog` | ^2.6.0 | 对话框插件 |
| `@tauri-apps/plugin-shell` | ^2.3.5 | Shell 插件 |
| `react` / `react-dom` | ^18.3.1 | UI 框架 |
| `vite` | ^6.0.0 | 构建工具 |
| `typescript` | ^5.5.0 | 类型系统 |

### 5.4 硬件交互

| 接口 | 协议 | 说明 |
|------|------|------|
| USB 串口 | UART 115200bps | ESP32 配置与烧录 |
| TCP 8032 | HTTP | OTA 更新端点 |
| TCP 8033 | HTTP | WASM 管理端点 |
| UDP 5006 | 自定义信标 | 节点发现广播 |
| mDNS | Bonjour/Avahi | 服务发现 |

### 5.5 工作区依赖关系

```
wifi-densepose-desktop
    ├── (无直接内部 crate 依赖)
    └── 外部工具:
        ├── espflash (CLI)
        └── sensing-server (子进程)

注意: 本 crate 是独立的 Tauri 应用，
      不直接依赖其他 wifi-densepose-* crates，
      通过 HTTP/Serial 与硬件和其他服务交互。
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险点 | 严重程度 | 描述 |
|--------|----------|------|
| OTA PSK 明文存储 | 中 | `ota_psk` 在配置中以明文形式存在，建议加密存储 |
| WiFi 密码明文传输 | 中 | 串口配置 WiFi 时密码以明文发送 |
| 无固件签名验证 | 高 | OTA 仅支持 HMAC，不支持完整的固件签名链 |
| 无 HTTPS | 中 | OTA/WASM 使用 HTTP 而非 HTTPS |

#### 6.1.2 可靠性风险

| 风险点 | 严重程度 | 描述 |
|--------|----------|------|
| espflash 外部依赖 | 中 | 依赖用户预装 espflash，未内置 |
| 进程终止竞争条件 | 中 | `stop_server` 中 SIGTERM/SIGKILL 与 `child.kill()` 可能竞争 |
| 串口超时硬编码 | 低 | `SERIAL_TIMEOUT_MS = 5000` 不可配置 |
| UDP 广播失败静默 | 低 | UDP 发现失败仅记录 warning，不返回错误 |

#### 6.1.3 兼容性风险

| 风险点 | 严重程度 | 描述 |
|--------|----------|------|
| Windows 信号处理 | 高 | `libc::kill` 仅在 Unix 可用，Windows 进程终止可能不完整 |
| macOS 串口回退 | 低 | macOS 串口检测有专门回退逻辑，但可能不完整 |
| 芯片类型检测 | 低 | 依赖 mDNS TXT 记录，旧固件可能不发送 |

### 6.2 边界条件

#### 6.2.1 数量限制

| 项目 | 限制 | 代码位置 |
|------|------|----------|
| 批量 OTA 并发 | `max_concurrent` 参数控制，默认 1 | `ota.rs:191` |
| 网格节点数 | 1-32（`generate_mesh_configs` 限制） | `provision.rs:225` |
| NVS 数据大小 | 最大 4096 字节 | `provision.rs:145-147` |
| 固件分块大小 | 256 字节 | `provision.rs:79` |
| OTA 超时 | 120 秒 | `ota.rs:18` |
| WASM 超时 | 30 秒 | `wasm.rs:13` |

#### 6.2.2 协议边界

| 协议 | 边界条件 |
|------|----------|
| mDNS 发现 | 3 秒超时，可能遗漏响应慢的节点 |
| UDP 发现 | 3 秒超时，依赖网络广播可达性 |
| 串口通信 | 115200bps，5 秒超时 |
| OTA 上传 | 单文件，内存中完整读取（大固件可能 OOM） |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **Windows 进程管理完善**
   - 当前 `stop_server` 对 Windows 的信号处理不完整
   - 建议：使用 `winapi` 或 `windows` crate 实现 `TerminateProcess`

2. **OTA 流式上传**
   - 当前 `ota_update` 将整个固件读入内存 (`file.read_to_end`)
   - 建议：使用 `reqwest::Body::stream` 实现流式上传，支持大固件

3. **固件签名链**
   - 当前仅支持 PSK HMAC，无公钥验证
   - 建议：增加 Ed25519 签名验证支持

#### 6.3.2 中优先级

4. **配置加密存储**
   - `ota_psk` 和 `wifi_password` 当前明文存储在 JSON
   - 建议：使用 `keyring` crate 或 OS 密钥链存储敏感配置

5. **内置 espflash**
   - 当前依赖外部 espflash 二进制
   - 建议：考虑集成 `espflash` 库（`cargo-espflash` 中的库部分）

6. **发现结果缓存**
   - 当前每次调用 `discover_nodes` 都重新扫描
   - 建议：增加缓存机制，支持增量更新

#### 6.3.3 低优先级

7. **WebSocket 实时推送**
   - 当前 UI 使用轮询获取状态
   - 建议：增加 WebSocket 支持，实时推送节点状态变化

8. **多语言支持**
   - 当前仅英文
   - 建议：增加 i18n 框架（如 `react-i18next`）

9. **日志持久化**
   - 当前日志仅输出到控制台
   - 建议：增加文件日志和日志查看器

#### 6.3.4 代码质量建议

| 建议 | 位置 | 说明 |
|------|------|------|
| 错误类型化 | 各 command 模块 | 当前大量使用 `String` 作为错误类型，建议定义具体错误枚举 |
| 配置验证增强 | `config.rs` | 增加更多字段的范围验证（如 IP 格式、端口范围） |
| 测试覆盖率 | `tests/` | 增加 mock HTTP 服务器测试（使用 `wiremock`） |
| 文档完善 | 各模块 | 增加更多 rustdoc 示例 |

### 6.4 测试现状

当前测试覆盖：

| 测试文件 | 测试数量 | 覆盖范围 |
|----------|----------|----------|
| `state.rs` | 4 个 | AppState 初始化、重置 |
| `discovery.rs` | 2 个 | 信标解析、VID/PID 检测 |
| `flash.rs` | 2 个 | 进度解析、芯片信息 |
| `ota.rs` | 2 个 | HMAC 签名、SHA-256 |
| `provision.rs` | 3 个 | 序列化/反序列化、配置验证、协议头 |
| `settings.rs` | 2 个 | 默认设置、序列化 |
| `api_integration.rs` | 15+ 个 | 端到端集成测试 |

**测试缺口**:
- 无 mock HTTP 测试（OTA/WASM 命令）
- 无串口通信测试（需要硬件或虚拟串口）
- 无进程管理测试（sensing-server 生命周期）

---

## 7. 附录

### 7.1 版本信息

| 项目 | 版本 |
|------|------|
| 应用版本 | 0.4.4 |
| Tauri | 2.x |
| Rust Edition | 2021 |
| Node.js (UI) | 18+ (推测) |

### 7.2 构建命令

```bash
# 开发模式
cd rust-port/wifi-densepose-rs
cargo tauri dev -p wifi-densepose-desktop

# 发布构建
cargo tauri build -p wifi-densepose-desktop

# 仅构建 Rust 部分
cargo build -p wifi-densepose-desktop --release

# 运行测试
cargo test -p wifi-densepose-desktop
```

### 7.3 相关文档

- Tauri v2 文档: https://v2.tauri.app/
- ESP32 编程指南: https://docs.espressif.com/
- RuView 项目 README: `rust-port/wifi-densepose-rs/README.md`

---

*文档结束*
