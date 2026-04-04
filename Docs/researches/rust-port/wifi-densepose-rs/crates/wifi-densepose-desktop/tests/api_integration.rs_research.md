# api_integration.rs 深度研究文档

## 1. 场景与职责

### 1.1 文件定位
- **路径**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/tests/api_integration.rs`
- **所属 Crate**: `wifi-densepose-desktop` (Tauri v2 桌面应用)
- **文件类型**: 集成测试文件 (Integration Test)
- **代码行数**: 420 行

### 1.2 核心职责

该文件是 **RuView WiFi DensePose** 桌面应用的 API 集成测试套件，负责在不启动 Tauri 运行时的情况下，对以下核心功能模块进行单元和集成测试：

1. **设备发现 (Discovery)**: ESP32 设备的 mDNS 和 UDP 广播发现机制
2. **设置管理 (Settings)**: 应用配置的序列化/反序列化
3. **服务器管理 (Server)**: 感知服务器进程的生命周期管理
4. **固件烧录 (Flash)**: ESP32 固件烧录进度解析和芯片类型验证
5. **OTA 更新 (OTA)**: 空中固件更新的加密签名验证
6. **设备配置 (Provision)**: NVS 分区配置格式验证
7. **WASM 运行时 (WASM)**: WebAssembly 模块验证
8. **状态管理 (State)**: 应用全局状态的初始化和重置
9. **节点注册表 (Node Registry)**: MAC 地址索引的节点管理

### 1.3 测试架构定位

```
测试金字塔位置:
    ┌─────────────────┐
    │   E2E Tests     │  (Tauri 端到端测试 - 不在此文件)
    ├─────────────────┤
    │ Integration     │  ← api_integration.rs (本文件)
    │    Tests        │
    ├─────────────────┤
    │   Unit Tests    │  (各模块内嵌 #[cfg(test)] 测试)
    └─────────────────┘
```

该文件位于测试金字塔的中间层，测试实际命令实现而不依赖 Tauri 运行时，实现了**快速、可靠、无需 GUI**的测试策略。

---

## 2. 功能点目的

### 2.1 测试分类概览

| 测试模块 | 测试函数数量 | 核心目的 |
|---------|-------------|---------|
| Discovery | 2 | 验证 ESP32 VID/PID 检测逻辑和 Beacon 协议解析 |
| Settings | 2 | 验证配置结构的默认值和序列化一致性 |
| Server | 1 | 验证服务器状态默认值 |
| Flash | 2 | 验证芯片类型枚举和烧录进度百分比解析 |
| OTA | 2 | 验证 SHA-256 哈希和 HMAC-SHA256 签名计算 |
| Provision | 2 | 验证 NVS CSV 格式和 Mesh 配置生成 |
| WASM | 2 | 验证 WASM 魔数字节和版本号 |
| State | 1 | 验证应用状态初始化 |
| Domain Model | 3 | 验证 HealthStatus、DiscoveryMethod、MeshRole 枚举序列化 |
| WiFi Config | 2 | 验证 WiFi 配置命令格式和凭据验证 |
| Node Registry | 1 | 验证节点注册表的 CRUD 操作 |
| MAC Address | 1 | 验证 MAC 地址结构体 |

### 2.2 各功能点详细说明

#### 2.2.1 串口设备发现测试 (`test_serial_port_detection_logic`)

**目的**: 验证 ESP32 USB-to-Serial 芯片的 VID/PID 检测逻辑

**支持的芯片类型**:
- **CP210x** (Silicon Labs): VID=0x10C4, PID=0xEA60/0xEA70
- **CH340/CH341** (QinHeng): VID=0x1A86, PID=0x7523/0x5523
- **FTDI**: VID=0x0403, PID=0x6001/0x6010/0x6011/0x6014/0x6015
- **ESP32-S2/S3 Native USB**: VID=0x303A (任意 PID)

#### 2.2.2 Beacon 协议解析测试 (`test_beacon_parsing`)

**目的**: 验证 UDP 发现 Beacon 的协议格式

**协议格式**:
```
RUVIEW_BEACON|<MAC>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>
```

**示例**: `RUVIEW_BEACON|AA:BB:CC:DD:EE:FF|1|0.3.0|esp32s3|coordinator|0|4`

#### 2.2.3 OTA 安全测试

**SHA-256 测试** (`test_sha256_hash`):
- 验证固件哈希计算产生 64 字符十六进制字符串
- 用于固件完整性校验

**HMAC 签名测试** (`test_hmac_signature`):
- 使用 HMAC-SHA256 计算 OTA 签名
- 支持预共享密钥 (PSK) 认证机制
- 签名长度: 64 字符十六进制 (32 字节)

#### 2.2.4 WiFi 配置测试

**命令格式测试** (`test_wifi_config_command_format`):
支持多种命令格式以兼容不同固件版本:
- `wifi_config <ssid> <password>\r\n`
- `wifi <ssid> <password>\r\n`
- `set ssid <ssid>\r\n`
- `set password <password>\r\n`

**凭据验证测试** (`test_wifi_credentials_validation`):
- SSID: 1-32 字符
- 密码: 8-63 字符 (WPA2 要求)

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 设备发现流程

```rust
// 双重发现策略 (mDNS + UDP)
pub async fn discover_nodes(timeout_ms: Option<u64>) -> Result<Vec<DiscoveredNode>, String> {
    let (mdns_nodes, udp_nodes) = tokio::join!(
        discover_via_mdns(timeout_duration),
        discover_via_udp(timeout_duration),
    );
    // MAC 地址去重合并
    merge_and_deduplicate(mdns_nodes, udp_nodes)
}
```

**mDNS 发现**:
- 服务类型: `_ruview._udp.local.`
- 使用 `mdns-sd` crate 实现跨平台 Bonjour/Avahi 支持
- 从 TXT 记录解析芯片类型、Mesh 角色、TDM 配置

**UDP 发现**:
- 广播端口: 5006
- 广播地址: `255.255.255.255:5006`
- 发送 magic: `RUVIEW_DISCOVER`
- 响应格式: `RUVIEW_BEACON|...`

#### 3.1.2 OTA 更新流程

```rust
pub async fn ota_update(
    node_ip: String,
    firmware_path: String,
    psk: Option<String>,
) -> Result<OtaResult, String> {
    // 1. 计算固件 SHA-256
    // 2. 如有 PSK，计算 HMAC-SHA256 签名
    // 3. POST multipart/form-data 到 http://<ip>:8032/ota/upload
    // 4. 等待设备重启确认
}
```

**HTTP 头**:
- `X-OTA-SHA256`: 固件哈希
- `X-OTA-Signature`: HMAC 签名 (可选)

**批量更新策略**:
- `sequential`: 顺序更新 (默认)
- `parallel`: 并行更新 (带信号量限制)
- `tdm_safe`: 考虑 TDM 时隙的安全更新

#### 3.1.3 固件烧录流程

```rust
pub async fn flash_firmware(
    port: String,
    firmware_path: String,
    chip: Option<String>,
    baud: Option<u32>,
) -> Result<FlashResult, String> {
    // 使用 espflash CLI 工具
    // 实时解析 stderr 输出获取进度
    // 通过 Tauri 事件发射进度更新
}
```

**进度解析**:
- 正则表达式: `r"(\d+)%"`
- 阶段映射: Connecting → Erasing → Writing → Verifying → Completed

### 3.2 关键数据结构

#### 3.2.1 节点领域模型

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/node.rs

pub struct DiscoveredNode {
    pub ip: String,
    pub mac: Option<String>,
    pub hostname: Option<String>,
    pub node_id: u8,
    pub firmware_version: Option<String>,
    pub health: HealthStatus,        // Online | Offline | Degraded
    pub chip: Chip,                  // Esp32 | Esp32s2 | Esp32s3 | Esp32c3 | Esp32c6
    pub mesh_role: MeshRole,         // Coordinator | Node | Aggregator
    pub discovery_method: DiscoveryMethod, // Mdns | UdpProbe | Manual | HttpSweep
    pub tdm_slot: Option<u8>,
    pub tdm_total: Option<u8>,
    pub capabilities: Option<NodeCapabilities>, // wasm, ota, csi
}

pub struct NodeRegistry {
    nodes: HashMap<MacAddress, DiscoveredNode>,
}
```

#### 3.2.2 应用状态

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/state.rs

pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,  // 发现的节点列表
    pub server: Mutex<ServerState>,        // 感知服务器进程
    pub flash: Mutex<FlashState>,          // 烧录进度
    pub ota: Mutex<OtaState>,              // OTA 更新跟踪
    pub settings: Mutex<SettingsState>,    // 设置缓存
}
```

#### 3.2.3 配置结构

```rust
// rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/config.rs

pub struct ProvisioningConfig {
    pub wifi_ssid: Option<String>,
    pub wifi_password: Option<String>,
    pub target_ip: Option<String>,
    pub target_port: Option<u16>,
    pub node_id: Option<u8>,
    pub tdm_slot: Option<u8>,
    pub tdm_total: Option<u8>,
    // ... 传感器阈值、信道列表等
}
```

### 3.3 协议与命令

#### 3.3.1 串口配置协议

**波特率**: 115200 bps
**命令格式** (文本协议，以 `\r\n` 结尾):

| 命令 | 说明 |
|-----|------|
| `wifi_config <ssid> <pass>` | 一次性配置 SSID 和密码 |
| `wifi <ssid> <pass>` | 简化版配置命令 |
| `set ssid <ssid>` | 单独设置 SSID |
| `set password <pass>` | 单独设置密码 |
| `reboot` | 重启设备 |

#### 3.3.2 NVS 配置协议

**二进制格式** (key-value with length prefixes):
```
[key_len: u8][key: bytes][value_len: u16][value: bytes]...
[0]  // End marker
```

**支持的键**:
- `wifi_ssid`, `wifi_pass`: WiFi 凭据
- `target_ip`, `target_port`: 数据目标地址
- `node_id`, `tdm_slot`, `tdm_total`: Mesh 网络配置
- `presence_th`, `fall_th`: 检测阈值
- `channels`: 逗号分隔的信道列表
- `ota_psk`: OTA 预共享密钥

#### 3.3.3 WASM 运行时协议

**端口**: 8033
**端点**:
- `GET /wasm/list`: 列出已加载模块
- `POST /wasm/upload`: 上传新模块
- `POST /wasm/{id}/{action}`: 控制模块 (start/stop/unload/restart)
- `GET /wasm/{id}`: 获取模块详情
- `GET /wasm/stats`: 运行时统计

**WASM 验证**:
- 魔数: `\0asm` (0x00 0x61 0x73 0x6D)
- 版本: 1 (0x01 0x00 0x00 0x00)

---

## 4. 关键代码路径与文件引用

### 4.1 被测代码文件映射

| 测试模块 | 被测文件路径 | 关键被测函数/结构 |
|---------|-------------|------------------|
| Discovery | `src/commands/discovery.rs` | `is_esp32_compatible()`, `parse_beacon_response()` |
| Settings | `src/commands/settings.rs` | `AppSettings`, `get_settings()`, `save_settings()` |
| Server | `src/state.rs` | `ServerState` |
| Flash | `src/commands/flash.rs` | `Chip` (来自 domain), `parse_progress_percentage()` |
| OTA | `src/commands/ota.rs` | `ota_update()`, `batch_ota_update()` |
| Provision | `src/commands/provision.rs` | `serialize_nvs_config()`, `generate_mesh_configs()` |
| WASM | `src/commands/wasm.rs` | `wasm_upload()`, `check_wasm_support()` |
| State | `src/state.rs` | `AppState`, `DiscoveryState`, `FlashState` |
| Domain | `src/domain/node.rs` | `HealthStatus`, `DiscoveryMethod`, `MeshRole`, `NodeRegistry`, `MacAddress` |

### 4.2 完整文件依赖图

```
api_integration.rs (测试文件)
    │
    ├──► src/lib.rs (库入口)
    │       ├──► commands/mod.rs
    │       │       ├──► discovery.rs ───► domain/node.rs
    │       │       ├──► flash.rs ───────► domain/node.rs (Chip)
    │       │       ├──► ota.rs
    │       │       ├──► provision.rs ───► domain/config.rs
    │       │       ├──► server.rs
    │       │       ├──► settings.rs
    │       │       └──► wasm.rs
    │       ├──► domain/mod.rs
    │       │       ├──► config.rs (ProvisioningConfig)
    │       │       ├──► firmware.rs
    │       │       └──► node.rs (DiscoveredNode, NodeRegistry, etc.)
    │       └──► state.rs (AppState, ServerState, FlashState, etc.)
    │
    └──► Cargo.toml (依赖: sha2, hmac, regex, serde, etc.)
```

### 4.3 关键代码路径详解

#### 4.3.1 VID/PID 检测路径

```rust
// api_integration.rs:32-50 (测试)
// 对应实现: src/commands/discovery.rs:394-412

fn is_esp32_vid_pid(vid: u16, pid: u16) -> bool {
    // CP210x (Silicon Labs)
    if vid == 0x10C4 && (pid == 0xEA60 || pid == 0xEA70) { return true; }
    // CH340/CH341 (QinHeng)
    if vid == 0x1A86 && (pid == 0x7523 || pid == 0x5523) { return true; }
    // FTDI
    if vid == 0x0403 && (pid == 0x6001 || pid == 0x6010 || ...) { return true; }
    // ESP32-S2/S3 native USB
    if vid == 0x303A { return true; }
    false
}
```

#### 4.3.2 Beacon 解析路径

```rust
// api_integration.rs:53-67 (测试)
// 对应实现: src/commands/discovery.rs:222-273

fn parse_beacon_response(data: &[u8], addr: SocketAddr) -> Option<DiscoveredNode> {
    let text = std::str::from_utf8(data).ok()?;
    let parts: Vec<&str> = text.split('|').collect();
    if parts.len() < 2 || parts[0] != "RUVIEW_BEACON" { return None; }
    // Parse fields...
}
```

#### 4.3.3 节点注册表路径

```rust
// api_integration.rs:370-405 (测试)
// 对应实现: src/domain/node.rs:99-133

pub struct NodeRegistry {
    nodes: HashMap<MacAddress, DiscoveredNode>,
}

impl NodeRegistry {
    pub fn upsert(&mut self, mac: MacAddress, node: DiscoveredNode) {
        self.nodes.insert(mac, node);
    }
    pub fn get(&self, mac: &MacAddress) -> Option<&DiscoveredNode> {
        self.nodes.get(mac)
    }
}
```

---

## 5. 依赖与外部交互

### 5.1 Crate 依赖

```toml
# Cargo.toml [dependencies]

# Tauri 框架
tauri = { version = "2", features = [] }
tauri-plugin-shell = "2"
tauri-plugin-dialog = "2"
tauri-build = { version = "2", features = [] }  # build-dependencies

# 序列化
serde = { workspace = true }
serde_json = { workspace = true }

# 异步运行时
tokio = { workspace = true }

# 发现 (mDNS + UDP)
mdns-sd = "0.11"
flume = "0.11"

# 串口通信
tokio-serial = "5.4"
serialport.workspace = true

# HTTP 客户端 (OTA/WASM)
reqwest = { version = "0.12", features = ["json", "multipart", "native-tls"] }

# 加密 (OTA PSK)
sha2 = "0.10"
hmac = "0.12"
hex = "0.4"

# 系统信息 (服务器管理)
sysinfo = "0.32"

# 正则表达式 (进度解析)
regex = "1.10"

# 时间处理
chrono = { version = "0.4", features = ["serde"] }

# Unix 信号处理
[target.'cfg(unix)'.dependencies]
libc = "0.2"
```

### 5.2 外部工具依赖

| 工具 | 用途 | 检查命令 |
|-----|------|---------|
| `espflash` | ESP32 固件烧录 | `espflash --version` |
| `sensing-server` | 感知服务器二进制 | 自动搜索或配置路径 |

**espflash 搜索路径**:
1. `which espflash` (PATH)
2. 返回二进制路径用于执行

**sensing-server 搜索路径**:
1. 配置中的 `server_path`
2. 应用资源目录: `Contents/Resources/bin/sensing-server`
3. 可执行文件同级目录
4. 系统 PATH

### 5.3 硬件交互

#### 5.3.1 串口通信

**平台差异**:
- **macOS**: `/dev/cu.usb*` (CP210x, CH340, FTDI)
- **Linux**: `/dev/ttyUSB*`, `/dev/ttyACM*`
- **Windows**: `COM3`, `COM4`, etc.

**配置参数**:
- 波特率: 115200 (配置), 921600 (烧录)
- 数据位: 8
- 停止位: 1
- 校验: None
- 超时: 3-5 秒

#### 5.3.2 网络协议

**端口使用**:
| 端口 | 协议 | 用途 |
|-----|------|------|
| 5006 | UDP | 设备发现广播 |
| 8032 | HTTP | OTA 更新端点 |
| 8033 | HTTP | WASM 运行时管理 |
| 8080 | HTTP | 感知服务器 (默认) |
| 8765 | WebSocket | 实时数据流 |
| 5005 | UDP | CSI 数据接收 |

### 5.4 测试依赖

```toml
# Cargo.toml [dev-dependencies]
# (继承 workspace 配置)
```

测试使用的外部 Crate:
- `regex`: 进度百分比解析测试
- `sha2`: SHA-256 哈希测试
- `hmac`: HMAC-SHA256 签名测试
- `serde_json`: 序列化测试

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 测试覆盖盲区

| 风险点 | 严重程度 | 说明 |
|-------|---------|------|
| 无实际硬件测试 | 高 | 所有串口/网络测试都是模拟的 |
| 无 Tauri 运行时测试 | 中 | 未测试实际命令处理器调用 |
| 无并发压力测试 | 中 | NodeRegistry 未测试并发访问 |
| 无错误路径测试 | 中 | 主要测试成功路径 |

#### 6.1.2 代码风险

**MAC 地址大小写敏感**:
```rust
// src/domain/node.rs:5-11
pub struct MacAddress(pub String);

// api_integration.rs:418-419
let mac2 = MacAddress::new("aa:bb:cc:dd:ee:ff");
assert_ne!(mac, mac2); // 大小写敏感比较可能导致重复节点
```
**建议**: 统一转换为大写存储和比较。

**正则表达式编译开销**:
```rust
// src/commands/flash.rs:275
let re = regex::Regex::new(r"(\d+)%").ok()?;  // 每行输出都编译
```
**建议**: 使用 `lazy_static` 或 `once_cell` 预编译。

**串口阻塞操作**:
```rust
// src/commands/discovery.rs:430-436
std::thread::sleep(Duration::from_millis(500));  // 同步阻塞
```
**建议**: 使用异步串口库或 tokio 的阻塞线程池。

### 6.2 边界条件

#### 6.2.1 已测试边界

- SSID 长度: 0, 1-32, 33+ 字符
- 密码长度: <8, 8-63, >63 字符
- NodeRegistry: 空、单节点、多节点
- Chip 枚举: 所有 5 种 ESP32 变体

#### 6.2.2 未测试边界

- 超长 Beacon 数据 (>256 字节)
- 特殊字符 SSID/密码 (Unicode, 空格)
- 并发节点发现 (竞态条件)
- 网络超时和重连
- 损坏的固件文件
- 无效的 WASM 文件

### 6.3 改进建议

#### 6.3.1 测试增强

1. **添加 Mock 测试**:
```rust
#[tokio::test]
async fn test_discover_nodes_with_mock() {
    // 使用 mockall 模拟 mdns-sd 和 UDP socket
}
```

2. **添加属性测试 (Property Testing)**:
```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn test_mac_address_parsing(s in "[0-9A-Fa-f:]{17}") {
        // 验证任意格式 MAC 地址都能正确解析
    }
}
```

3. **添加并发测试**:
```rust
#[tokio::test]
async fn test_node_registry_concurrent_access() {
    // 测试多线程并发 upsert/get
}
```

#### 6.3.2 代码改进

1. **MAC 地址规范化**:
```rust
impl MacAddress {
    pub fn new(addr: impl Into<String>) -> Self {
        Self(addr.into().to_uppercase())  // 统一大写
    }
}

impl PartialEq for MacAddress {
    fn eq(&self, other: &Self) -> bool {
        self.0.eq_ignore_ascii_case(&other.0)
    }
}
```

2. **正则预编译**:
```rust
use once_cell::sync::Lazy;

static PROGRESS_RE: Lazy<regex::Regex> = 
    Lazy::new(|| regex::Regex::new(r"(\d+)%").unwrap());
```

3. **异步串口**:
```rust
// 使用 tokio-serial 的异步 API
let (mut reader, mut writer) = tokio::io::split(port);
```

#### 6.3.3 架构改进

1. **测试分层**:
```
tests/
├── unit/           # 纯单元测试
├── integration/    # 集成测试 (当前文件)
├── hardware/       # 需要实际硬件的测试 (条件编译)
└── e2e/            # Tauri 端到端测试
```

2. **测试固件**:
- 添加 `tests/fixtures/` 目录存放测试固件文件
- 添加有效/无效 WASM 文件样本

3. **CI 集成**:
```yaml
# .github/workflows/test.yml
- name: Run integration tests
  run: cargo test -p wifi-densepose-desktop --test api_integration
  
- name: Run with hardware (optional)
  run: cargo test -p wifi-densepose-desktop --test hardware --features hardware-tests
  continue-on-error: true
```

### 6.4 性能考虑

| 操作 | 当前复杂度 | 潜在问题 | 优化建议 |
|-----|-----------|---------|---------|
| NodeRegistry.upsert | O(1) | HashMap 扩容 | 预分配容量 |
| discover_nodes | O(n*m) | 双重发现 | 使用通道合并 |
| NVS 序列化 | O(k) | 多次内存分配 | 使用 BufWriter |
| 进度解析 | O(n) | 每行正则编译 | 预编译正则 |

---

## 7. 总结

`api_integration.rs` 是 `wifi-densepose-desktop` crate 的核心测试文件，覆盖了设备发现、固件管理、OTA 更新、WASM 运行时等关键功能的集成测试。测试设计遵循了**不依赖 Tauri 运行时**的原则，实现了快速可靠的测试执行。

### 关键优势
1. **全面覆盖**: 12 个测试模块，21 个测试函数
2. **零外部依赖**: 无需硬件或网络即可运行
3. **领域模型验证**: 确保序列化/反序列化一致性
4. **协议验证**: 验证 Beacon、NVS、OTA 等协议格式

### 主要不足
1. **无实际硬件测试**: 串口和网络操作均为模拟
2. **无并发测试**: NodeRegistry 等共享状态未测试并发访问
3. **大小写敏感**: MAC 地址比较存在潜在问题
4. **错误路径覆盖不足**: 主要测试成功场景

### 建议优先级
1. **高**: 修复 MAC 地址大小写敏感问题
2. **高**: 预编译正则表达式
3. **中**: 添加并发测试
4. **中**: 添加 Mock 测试框架
5. **低**: 添加属性测试
