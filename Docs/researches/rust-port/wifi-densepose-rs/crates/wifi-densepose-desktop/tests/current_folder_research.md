# wifi-densepose-desktop/tests 目录研究文档

## 研究范围

本研究覆盖 `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/tests/` 目录及其上下文依赖，包括：
- 测试文件：`api_integration.rs`
- 被测源码：`src/` 目录下的所有模块
- 配置文件：`Cargo.toml`

---

## 1. 场景与职责

### 1.1 目录定位

`tests/` 目录包含 **Tauri v2 桌面应用的集成测试**，测试对象是整个 crate 的公共 API（Tauri commands）。这些测试在不启动 Tauri 运行时的前提下，验证核心业务逻辑的正确性。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| API 集成测试 | 测试所有 Tauri command 函数的核心逻辑 |
| 领域模型验证 | 验证数据结构序列化/反序列化 |
| 协议格式测试 | 验证与 ESP32 设备的通信协议 |
| 加密/哈希测试 | 验证 OTA 安全机制 |
| 状态管理测试 | 验证应用状态初始化与重置 |

### 1.3 被测系统架构

```
wifi-densepose-desktop (Tauri v2 App)
├── commands/          # Tauri Commands (API 层)
│   ├── discovery.rs   # 节点发现 (mDNS + UDP)
│   ├── flash.rs       # 固件烧录 (espflash 封装)
│   ├── ota.rs         # OTA 更新 (HTTP 多部分上传)
│   ├── provision.rs   # NVS 配置 (串口协议)
│   ├── server.rs      # 感知服务器管理
│   ├── settings.rs    # 应用设置持久化
│   └── wasm.rs        # WASM 模块管理
├── domain/            # 领域层
│   ├── node.rs        # 节点实体、MAC 地址、健康状态
│   ├── config.rs      # 配置结构体
│   └── firmware.rs    # 固件生命周期
└── state.rs           # 应用状态 (AppState)
```

---

## 2. 功能点目的

### 2.1 测试模块划分

| 测试模块 | 测试数量 | 目的 |
|----------|----------|------|
| Discovery Tests | 2 | 串口检测逻辑、Beacon 解析 |
| Settings Tests | 2 | 设置结构默认值、序列化 |
| Server Tests | 1 | 服务器状态默认值 |
| Flash Tests | 2 | 芯片变体、进度解析 |
| OTA Tests | 2 | SHA256 哈希、HMAC 签名 |
| Provision Tests | 2 | NVS CSV 格式、Mesh 配置生成 |
| WASM Tests | 2 | WASM 魔数、版本号 |
| State Tests | 1 | 应用状态初始化 |
| Domain Model Tests | 3 | 健康状态、发现方法、Mesh 角色枚举 |
| WiFi Config Tests | 2 | 命令格式、凭证验证 |
| Node Registry Tests | 1 | 节点注册表 CRUD |
| MAC Address Tests | 1 | MAC 地址处理 |

**总计：21 个测试用例**

### 2.2 各功能点详细说明

#### 2.2.1 节点发现 (Discovery)

**目的**：自动发现局域网中的 ESP32 CSI 节点

**双模式发现策略**：
1. **mDNS 发现**：浏览 `_ruview._udp.local.` 服务类型
2. **UDP 广播发现**：向端口 5006 发送 `RUVIEW_DISCOVER` 广播

**Beacon 协议格式**：
```
RUVIEW_BEACON|<MAC>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>
```

**支持的 USB 转串口芯片**：
| VID | PID | 芯片型号 |
|-----|-----|----------|
| 0x10C4 | 0xEA60/0xEA70 | CP2102/CP2104 (Silicon Labs) |
| 0x1A86 | 0x7523/0x5523 | CH340/CH341 (QinHeng) |
| 0x0403 | 0x6001/0x6010/... | FTDI FT232/FT2232 |
| 0x303A | * | ESP32-S2/S3 原生 USB |

#### 2.2.2 固件烧录 (Flash)

**目的**：通过串口将固件二进制文件烧录到 ESP32

**技术实现**：
- 调用外部 `espflash` CLI 工具
- 解析 stderr 输出提取进度百分比
- 支持芯片类型：esp32, esp32s2, esp32s3, esp32c3, esp32c6
- 默认波特率：921600

**进度阶段**：
1. `connecting` (0-5%)
2. `erasing` (20%)
3. `writing` (20-90%，动态计算)
4. `verifying` (95%)
5. `completed` (100%)

#### 2.2.3 OTA 更新 (Over-The-Air)

**目的**：通过 HTTP 向已部署的节点推送固件更新

**安全机制**：
- 固件 SHA-256 哈希验证
- 可选 HMAC-SHA256 签名（使用 PSK）
- 签名头：`X-OTA-Signature`

**协议流程**：
1. 计算固件 SHA-256
2. 使用 PSK 生成 HMAC 签名（可选）
3. POST multipart/form-data 到 `http://<node>:8032/ota/upload`
4. 等待设备重启确认（30 秒超时）

**批量更新策略**：
- `sequential`：顺序更新（默认）
- `parallel`：并行更新（带信号量控制并发数）

#### 2.2.4 配置下发 (Provision)

**目的**：通过串口向 ESP32 写入 NVS（非易失性存储）配置

**串口协议**：
```
Header:  RUVIEW_NVS (10 bytes magic) + version (1 byte) + size (4 bytes)
ACK:     ACK\n (4 bytes)
Data:    <NVS binary data in chunks>
Checksum: <8 hex chars>\n
Response: OK/ERR
```

**NVS 数据格式**（自定义二进制）：
```
[key_len: u8][key: bytes][value_len: u16][value: bytes]...
[0]  // end marker
```

**配置字段**：
- WiFi: `wifi_ssid`, `wifi_password`
- 网络: `target_ip`, `target_port`
- Mesh: `node_id`, `tdm_slot`, `tdm_total`
- 阈值: `presence_thresh`, `fall_thresh`
- 其他: `channel_list`, `power_duty`, `ota_psk` 等

#### 2.2.5 感知服务器管理 (Server)

**目的**：管理 `wifi-densepose-sensing-server` 子进程

**功能**：
- 启动/停止/重启服务器
- 监控进程资源使用（内存、CPU）
- 支持优雅终止（SIGTERM → SIGKILL）

**二进制查找顺序**：
1. 自定义路径（配置）
2. 应用资源目录（`Contents/Resources/bin/`）
3. 可执行文件同级目录
4. 系统 PATH

#### 2.2.6 WASM 模块管理

**目的**：管理 ESP32 上运行的 WebAssembly 边缘模块

**HTTP API**（端口 8033）：
| 端点 | 方法 | 功能 |
|------|------|------|
| `/wasm/list` | GET | 列出所有模块 |
| `/wasm/upload` | POST | 上传新模块 |
| `/wasm/<id>` | GET | 获取模块详情 |
| `/wasm/<id>/<action>` | POST | 控制模块（start/stop/unload/restart）|
| `/wasm/stats` | GET | 运行时统计 |

**WASM 验证**：
- 魔数检查：`\0asm`（4 bytes）
- 版本检查：`0x01 0x00 0x00 0x00`

#### 2.2.7 应用设置 (Settings)

**目的**：持久化存储用户配置

**存储位置**：`app_data_dir/settings.json`

**默认配置**：
```json
{
  "server_http_port": 8080,
  "server_ws_port": 8765,
  "server_udp_port": 5005,
  "bind_address": "127.0.0.1",
  "auto_discover": true,
  "discover_interval_ms": 10000,
  "theme": "dark"
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 发现节点 (DiscoveredNode)

```rust
pub struct DiscoveredNode {
    pub ip: String,
    pub mac: Option<String>,
    pub hostname: Option<String>,
    pub node_id: u8,
    pub firmware_version: Option<String>,
    pub health: HealthStatus,      // Online | Offline | Degraded
    pub last_seen: String,         // RFC3339
    pub chip: Chip,                // Esp32 | Esp32s2 | Esp32s3 | Esp32c3 | Esp32c6
    pub mesh_role: MeshRole,       // Coordinator | Node | Aggregator
    pub discovery_method: DiscoveryMethod, // Mdns | UdpProbe | HttpSweep | Manual
    pub tdm_slot: Option<u8>,
    pub tdm_total: Option<u8>,
    pub edge_tier: Option<u8>,
    pub uptime_secs: Option<u64>,
    pub capabilities: Option<NodeCapabilities>, // wasm, ota, csi
    pub friendly_name: Option<String>,
    pub notes: Option<String>,
}
```

#### 3.1.2 应用状态 (AppState)

```rust
pub struct AppState {
    pub discovery: Mutex<DiscoveryState>,  // 发现的节点列表
    pub server: Mutex<ServerState>,        // 服务器进程状态
    pub flash: Mutex<FlashState>,          // 烧录进度
    pub ota: Mutex<OtaState>,              // OTA 更新跟踪
    pub settings: Mutex<SettingsState>,    // 设置缓存
}
```

#### 3.1.3 烧录进度 (FlashProgress)

```rust
pub struct FlashProgress {
    pub phase: String,           // connecting | erasing | writing | verifying | completed | failed
    pub progress_pct: f32,
    pub bytes_written: u64,
    pub bytes_total: u64,
    pub message: Option<String>,
}
```

### 3.2 关键流程

#### 3.2.1 节点发现流程

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│   Client    │────▶│  discover_nodes  │────▶│ mDNS Browse │
└─────────────┘     └──────────────────┘     └─────────────┘
                            │
                            ▼
                     ┌─────────────┐
                     │ UDP Broadcast│
                     └─────────────┘
                            │
                            ▼
                     ┌─────────────┐
                     │NodeRegistry │ (去重)
                     └─────────────┘
                            │
                            ▼
                     ┌─────────────┐
                     │  AppState   │ (更新全局状态)
                     └─────────────┘
```

#### 3.2.2 OTA 更新流程

```
1. 读取固件文件
2. 计算 SHA-256 哈希
3. 使用 PSK 计算 HMAC-SHA256 签名（可选）
4. 构建 multipart/form-data:
   - firmware: <binary>
   - sha256: <hash>
   - size: <bytes>
5. POST http://<node>:8032/ota/upload
   Headers:
   - X-OTA-SHA256: <hash>
   - X-OTA-Signature: <signature> (optional)
6. 等待 HTTP 响应
7. 轮询 /ota/status 等待设备重启（最多 30s）
8. 返回结果
```

#### 3.2.3 配置下发流程

```
1. 验证 ProvisioningConfig
2. 序列化为 NVS 二进制格式
3. 计算 SHA-256 校验和（前 8 字节 hex）
4. 打开串口（115200 baud）
5. 发送 Header: RUVIEW_NVS + version + size
6. 等待 ACK
7. 分块发送数据（256 bytes/chunk）
8. 发送校验和
9. 等待设备确认（OK/ERR）
```

### 3.3 协议与命令

#### 3.3.1 WiFi 配置串口命令

支持多种命令格式以兼容不同固件版本：
```
wifi_config <ssid> <password>\r\n
wifi <ssid> <password>\r\n
set ssid <ssid>\r\n
set password <password>\r\n
reboot\r\n
```

#### 3.3.2 NVS 读取/擦除命令

```
读取:  RUVIEW_NVS_READ\n
擦除:  RUVIEW_NVS_ERASE\n
响应:  <4 bytes size> + <NVS data>  或  OK/ERR
```

---

## 4. 关键代码路径与文件引用

### 4.1 测试文件

| 文件路径 | 行数 | 说明 |
|----------|------|------|
| `tests/api_integration.rs` | 420 | 集成测试主文件 |

### 4.2 被测源码文件

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `src/lib.rs` | 52 | Crate 入口，Tauri Builder 配置 |
| `src/main.rs` | 8 | 应用程序入口 |
| `src/state.rs` | 207 | 应用状态管理 |
| `src/commands/mod.rs` | 7 | Command 模块导出 |
| `src/commands/discovery.rs` | 540 | 节点发现、串口检测、WiFi 配置 |
| `src/commands/flash.rs` | 357 | 固件烧录、进度跟踪 |
| `src/commands/ota.rs` | 448 | OTA 更新、批量更新 |
| `src/commands/provision.rs` | 507 | NVS 配置下发、读取、擦除 |
| `src/commands/server.rs` | 403 | 感知服务器进程管理 |
| `src/commands/settings.rs` | 101 | 应用设置持久化 |
| `src/commands/wasm.rs` | 377 | WASM 模块管理 |
| `src/domain/mod.rs` | 3 | Domain 模块导出 |
| `src/domain/node.rs` | 133 | 节点实体、MAC 地址、注册表 |
| `src/domain/config.rs` | 89 | 配置结构体、验证逻辑 |
| `src/domain/firmware.rs` | 77 | 固件生命周期、会话管理 |

### 4.3 关键代码片段

#### 4.3.1 ESP32 USB VID/PID 检测

```rust
// src/commands/discovery.rs:394-412
fn is_esp32_compatible(vid: u16, pid: u16) -> bool {
    // CP210x (Silicon Labs)
    if vid == 0x10C4 && (pid == 0xEA60 || pid == 0xEA70) {
        return true;
    }
    // CH340/CH341 (QinHeng)
    if vid == 0x1A86 && (pid == 0x7523 || pid == 0x5523) {
        return true;
    }
    // FTDI
    if vid == 0x0403 && (pid == 0x6001 || pid == 0x6010 || pid == 0x6011 || pid == 0x6014 || pid == 0x6015) {
        return true;
    }
    // ESP32-S2/S3 native USB
    if vid == 0x303A {
        return true;
    }
    false
}
```

#### 4.3.2 Beacon 响应解析

```rust
// src/commands/discovery.rs:222-273
fn parse_beacon_response(data: &[u8], addr: SocketAddr) -> Option<DiscoveredNode> {
    let text = std::str::from_utf8(data).ok()?;
    let parts: Vec<&str> = text.split('|').collect();

    if parts.len() < 2 || parts[0] != "RUVIEW_BEACON" {
        return None;
    }

    let mac = parts.get(1).map(|s| s.to_string());
    let node_id = parts.get(2).and_then(|s| s.parse().ok()).unwrap_or(0);
    // ... 解析其他字段
}
```

#### 4.3.3 HMAC-SHA256 签名

```rust
// src/commands/ota.rs:62-70
let signature = if let Some(ref key) = psk {
    let mut mac = HmacSha256::new_from_slice(key.as_bytes())
        .map_err(|e| format!("Invalid PSK: {}", e))?;
    mac.update(&firmware_data);
    Some(hex::encode(mac.finalize().into_bytes()))
} else {
    None
};
```

---

## 5. 依赖与外部交互

### 5.1 Cargo 依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| tauri | 2 | 桌面应用框架 |
| tauri-plugin-shell | 2 | 系统 shell 调用 |
| tauri-plugin-dialog | 2 | 文件对话框 |
| serde | workspace | 序列化 |
| tokio | workspace | 异步运行时 |
| mdns-sd | 0.11 | mDNS 服务发现 |
| tokio-serial | 5.4 | 串口通信 |
| serialport | workspace | 串口配置 |
| reqwest | 0.12 | HTTP 客户端 |
| sha2 | 0.10 | SHA-256 哈希 |
| hmac | 0.12 | HMAC 签名 |
| sysinfo | 0.32 | 进程监控 |
| regex | 1.10 | 进度解析 |
| hex | 0.4 | 十六进制编码 |
| uuid | 1.0 | 会话 ID |
| chrono | 0.4 | 时间戳 |
| flume | 0.11 | 通道通信 |
| futures | 0.3 | 异步工具 |
| tracing | 0.1 | 日志 |
| libc | 0.2 | Unix 信号（仅限 Unix）|

### 5.2 外部工具依赖

| 工具 | 用途 | 安装方式 |
|------|------|----------|
| espflash | ESP32 固件烧录 | `cargo install espflash` |
| sensing-server | 感知服务器 | 随应用打包或独立构建 |

### 5.3 网络端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 5005 | UDP | 感知服务器数据接收 |
| 5006 | UDP | 节点发现广播 |
| 8032 | HTTP | OTA 更新端点 |
| 8033 | HTTP | WASM 管理端点 |
| 8080 | HTTP | 感知服务器 HTTP API |
| 8765 | WebSocket | 感知服务器 WebSocket |

### 5.4 硬件接口

| 接口 | 用途 |
|------|------|
| USB 串口 | ESP32 烧录、配置、调试 |
| WiFi | 节点发现、OTA、WASM 管理 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 测试覆盖不足

| 风险 | 说明 | 影响 |
|------|------|------|
| 无集成测试 | 所有测试都是单元测试，未测试实际硬件交互 | 无法发现实际串口/网络问题 |
| Mock 缺失 | 未使用 mock 测试外部依赖（espflash、HTTP）| 测试与实际行为可能不一致 |
| 并发测试缺失 | 未测试并发场景（如同时烧录多个设备）| 竞态条件风险 |

#### 6.1.2 代码风险

| 风险点 | 位置 | 说明 |
|--------|------|------|
| `unwrap()` 使用 | `state.rs:144, 149` | 测试中使用 unwrap，可能导致 panic |
| 硬编码超时 | `ota.rs:18` | OTA 超时 120 秒，可能不适用于大固件 |
| 进程终止信号 | `server.rs:170-177` | Unix-only 的 SIGTERM/SIGKILL，Windows 不支持 |
| MAC 地址大小写 | `tests/api_integration.rs:418-419` | 测试显示大小写敏感，可能导致去重失败 |

#### 6.1.3 安全风险

| 风险 | 位置 | 说明 |
|------|------|------|
| PSK 明文存储 | `settings.rs:14` | `ota_psk` 以明文存储在 JSON 中 |
| 串口权限 | `discovery.rs:430-433` | 需要串口读写权限，可能失败 |
| 命令注入 | `flash.rs:50-63` | 使用 `Command::new` 拼接参数，需确保输入安全 |

### 6.2 边界条件

#### 6.2.1 已处理的边界

| 边界 | 处理方式 |
|------|----------|
| SSID 长度 | 1-32 字符（测试验证） |
| 密码长度 | 8-63 字符（WPA2 要求） |
| TDM slot | 必须小于 tdm_total（config.rs:35-41 验证） |
| 节点数量 | 1-32（provision.rs:225-226 限制） |
| NVS 大小 | 最大 4096 字节（provision.rs:145-147 检查） |
| 固件大小 | u64 范围，实际受限于内存 |

#### 6.2.2 未处理的边界

| 边界 | 风险 |
|------|------|
| 超长固件路径 | 未验证路径长度限制 |
| 特殊字符 SSID/密码 | 未转义特殊字符，可能导致命令解析错误 |
| 网络分区 | 未处理节点中途离线的情况 |
| 磁盘空间 | 未检查临时文件存储空间 |

### 6.3 改进建议

#### 6.3.1 测试改进

```rust
// 建议：添加 mock 测试示例
#[tokio::test]
async fn test_ota_with_mock_server() {
    let mock_server = mockito::Server::new_async().await;
    // 模拟 OTA 端点响应
    // 测试上传逻辑
}
```

| 优先级 | 建议 | 工作量 |
|--------|------|--------|
| 高 | 添加 mock HTTP 服务器测试 OTA/WASM | 中等 |
| 高 | 添加串口 mock 测试配置下发 | 中等 |
| 中 | 添加并发测试（多节点同时更新）| 中等 |
| 中 | 添加性能基准测试（大固件上传）| 低 |
| 低 | 添加模糊测试（随机配置输入）| 高 |

#### 6.3.2 代码改进

| 优先级 | 建议 | 位置 |
|--------|------|------|
| 高 | 加密存储 PSK | `settings.rs` |
| 高 | 添加 Windows 进程终止支持 | `server.rs` |
| 中 | 统一 MAC 地址大小写处理 | `domain/node.rs` |
| 中 | 添加参数验证（防止命令注入）| `flash.rs` |
| 低 | 使用类型化错误替代 String | 所有 commands |

#### 6.3.3 架构改进

| 优先级 | 建议 | 说明 |
|--------|------|------|
| 中 | 提取协议常量到单独模块 | 避免魔法字符串分散 |
| 中 | 使用 trait 抽象硬件操作 | 便于测试和移植 |
| 低 | 添加 metrics 埋点 | 监控发现率、OTA 成功率等 |

### 6.4 测试执行

```bash
# 运行所有测试
cd rust-port/wifi-densepose-rs
cargo test -p wifi-densepose-desktop

# 运行特定模块测试
cargo test -p wifi-densepose-desktop test_serial_port_detection_logic
cargo test -p wifi-densepose-desktop test_node_registry

# 包含被忽略的测试（如果有）
cargo test -p wifi-densepose-desktop -- --ignored
```

---

## 7. 总结

`wifi-densepose-desktop/tests/api_integration.rs` 是一个**中等规模的集成测试文件**，覆盖了 Tauri 桌面应用的核心 API。测试设计合理，涵盖了：

1. **领域模型**：节点、MAC 地址、健康状态等枚举和结构体
2. **协议格式**：Beacon 解析、NVS 序列化、WASM 魔数
3. **安全机制**：SHA-256、HMAC-SHA256
4. **状态管理**：AppState 初始化和重置

**主要不足**：
- 缺乏与外部依赖（HTTP、串口、espflash）的 mock 测试
- 缺乏并发测试
- 部分边界条件未覆盖

**建议优先级**：
1. 添加 mock HTTP 测试（OTA/WASM）
2. 加密存储敏感配置（PSK）
3. 统一 MAC 地址处理逻辑
