# Domain Layer Research: wifi-densepose-desktop/src/domain

## 1. 场景与职责

### 1.1 模块定位
`domain` 模块是 RuView WiFi DensePose 桌面应用的**核心领域层**，负责定义 ESP32 CSI (Channel State Information) 节点管理系统的核心业务实体、值对象和聚合根。该层采用领域驱动设计(DDD)模式，为上层应用命令层提供类型安全的数据模型。

### 1.2 业务场景
- **ESP32 CSI 节点发现与管理**：支持通过 mDNS 和 UDP 广播发现网络中的 ESP32 设备
- **固件生命周期管理**：支持串口烧录(Flash)和 OTA(Over-The-Air) 更新
- **节点配置管理**：NVS (Non-Volatile Storage) 配置的分发与验证
- **Mesh 网络管理**：多节点 TDM (Time Division Multiplexing) 时隙分配
- **WASM 边缘计算**：支持向节点上传和运行 WebAssembly 模块

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────┐
│                     Tauri Frontend (UI)                      │
├─────────────────────────────────────────────────────────────┤
│  Commands Layer (commands/)                                  │
│  ├── discovery.rs  → 使用 domain::node::*                    │
│  ├── provision.rs  → 使用 domain::config::*                  │
│  ├── flash.rs      → (独立实现)                              │
│  ├── ota.rs        → (独立实现)                              │
│  ├── wasm.rs       → (独立实现)                              │
│  ├── server.rs     → (独立实现)                              │
│  └── settings.rs   → (独立实现)                              │
├─────────────────────────────────────────────────────────────┤
│  State Layer (state.rs)                                      │
│  └── DiscoveryState.nodes: Vec<DiscoveredNode>              │
├─────────────────────────────────────────────────────────────┤
│  ★ DOMAIN LAYER (domain/) ★                                  │
│  ├── node.rs   - 节点实体、MAC值对象、节点注册表              │
│  ├── config.rs - 配置实体、Mesh配置聚合                       │
│  └── firmware.rs - 固件实体、OTA/Flash会话                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 node.rs - 节点管理领域模型

| 类型 | 目的 | 关键字段/变体 |
|------|------|--------------|
| `MacAddress` | MAC地址值对象，去重键 | `String` 包装器，实现 `Hash`+`Eq` |
| `HealthStatus` | 节点健康状态机 | `Online`/`Offline`/`Degraded` |
| `Chip` | ESP32芯片变体识别 | `Esp32`/`Esp32s2`/`Esp32s3`/`Esp32c3`/`Esp32c6` |
| `MeshRole` | Mesh网络角色 | `Coordinator`/`Node`/`Aggregator` |
| `DiscoveryMethod` | 发现方式溯源 | `Mdns`/`UdpProbe`/`HttpSweep`/`Manual` |
| `NodeCapabilities` | 能力标志位 | `wasm`, `ota`, `csi` |
| `DiscoveredNode` | 节点聚合实体 | IP、MAC、固件版本、TDM信息、能力等 |
| `NodeRegistry` | 节点聚合根 | `HashMap<MacAddress, DiscoveredNode>` |

### 2.2 config.rs - 配置管理领域模型

| 类型 | 目的 | 关键功能 |
|------|------|----------|
| `ProvisioningConfig` | 单节点NVS配置 | 22个可选字段，支持序列化/验证 |
| `MeshConfig` | Mesh网络批量配置 | `common` + `nodes` 覆盖机制 |
| `MeshNodeEntry` | 单节点覆盖项 | `port`, `node_id`, `tdm_slot` |

**配置字段清单**：
- 网络: `wifi_ssid`, `wifi_password`, `target_ip`, `target_port`
- TDM: `node_id`, `tdm_slot`, `tdm_total`
- 边缘计算: `edge_tier`, `wasm_max_modules`, `wasm_verify`
- 感知参数: `presence_thresh`, `fall_thresh`, `vital_window`, `vital_interval_ms`, `top_k_count`
- 射频: `channel_list`, `dwell_ms`, `power_duty`, `hop_count`
- 安全: `ota_psk`

### 2.3 firmware.rs - 固件生命周期领域模型

| 类型 | 目的 | 关键字段 |
|------|------|----------|
| `FirmwareBinary` | 固件元数据 | `path`, `size_bytes`, `version`, `chip_type` |
| `FlashPhase` | 串口烧录状态机 | `Connecting`→`Erasing`→`Writing`→`Verifying`→`Completed`/`Failed` |
| `FlashSession` | 烧录会话聚合 | `id`, `port`, `phase`, 进度追踪 |
| `OtaPhase` | OTA更新状态机 | `Uploading`→`Rebooting`→`Verifying`→`Completed`/`Failed` |
| `OtaSession` | OTA会话聚合 | `target_ip`, `target_mac`, 进度追踪 |
| `OtaStrategy` | 批量更新策略 | `Sequential`/`TdmSafe`/`Parallel` |
| `BatchOtaSession` | 批量OTA协调 | `max_concurrent`, `node_count`, 完成统计 |

---

## 3. 具体技术实现

### 3.1 关键数据结构详解

#### 3.1.1 DiscoveredNode (node.rs:76-96)
```rust
pub struct DiscoveredNode {
    pub ip: String,                          // 节点IP地址
    pub mac: Option<String>,                 // MAC地址（去重键）
    pub hostname: Option<String>,            // mDNS主机名
    pub node_id: u8,                         // Mesh网络节点ID
    pub firmware_version: Option<String>,    // 固件版本
    pub health: HealthStatus,                // 在线状态
    pub last_seen: String,                   // ISO8601时间戳
    pub chip: Chip,                          // 芯片类型
    pub mesh_role: MeshRole,                 // Mesh角色
    pub discovery_method: DiscoveryMethod,   // 发现方式
    pub tdm_slot: Option<u8>,                // TDM时隙（0-based）
    pub tdm_total: Option<u8>,               // TDM总时隙数
    pub edge_tier: Option<u8>,               // 边缘计算层级
    pub uptime_secs: Option<u64>,            // 运行时长
    pub capabilities: Option<NodeCapabilities>, // 能力标志
    pub friendly_name: Option<String>,       // 用户自定义名称
    pub notes: Option<String>,               // 用户备注
}
```

#### 3.1.2 NodeRegistry 聚合根 (node.rs:99-133)
```rust
pub struct NodeRegistry {
    nodes: HashMap<MacAddress, DiscoveredNode>,
}

impl NodeRegistry {
    pub fn upsert(&mut self, mac: MacAddress, node: DiscoveredNode)
    pub fn get(&self, mac: &MacAddress) -> Option<&DiscoveredNode>
    pub fn all(&self) -> Vec<&DiscoveredNode>
}
```
**设计决策**：使用 MAC 地址作为唯一键，支持同一 IP 变化时的节点识别。

#### 3.1.3 ProvisioningConfig 验证 (config.rs:34-61)
```rust
pub fn validate(&self) -> Result<(), String> {
    // 不变式1: tdm_slot < tdm_total
    if let (Some(slot), Some(total)) = (self.tdm_slot, self.tdm_total) {
        if slot >= total { return Err(...); }
    }
    // 不变式2: channel_list.len() == hop_count
    if let (Some(ref channels), Some(hops)) = (&self.channel_list, self.hop_count) {
        if channels.len() != hops as usize { return Err(...); }
    }
    // 不变式3: 10 <= power_duty <= 100
    if let Some(duty) = self.power_duty {
        if !(10..=100).contains(&duty) { return Err(...); }
    }
    Ok(())
}
```

### 3.2 关键流程

#### 3.2.1 节点发现流程 (discovery.rs)
```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  mDNS Discovery │     │  UDP Discovery   │     │  NodeRegistry   │
│  (mdns-sd crate)│     │  (broadcast)     │     │  (deduplicate)  │
└────────┬────────┘     └────────┬─────────┘     └────────┬────────┘
         │                       │                        │
         ▼                       ▼                        ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ _ruview._udp    │     │ RUVIEW_DISCOVER  │     │ MAC-based merge │
│ service browse  │     │ beacon to :5006  │     │ upsert()        │
└────────┬────────┘     └────────┬─────────┘     └────────┬────────┘
         │                       │                        │
         ▼                       ▼                        ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ ServiceResolved │     │ RUVIEW_BEACON    │     │ Vec<Discovered  │
│ parse props     │     │ parse response   │     │ Node> result    │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

**Beacon 协议格式** (discovery.rs:221-223):
```
RUVIEW_BEACON|<mac>|<node_id>|<version>|<chip>|<role>|<tdm_slot>|<tdm_total>
```

#### 3.2.2 NVS 配置分发流程 (provision.rs)
```
┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ ProvisioningConfig│ -> │ serialize_nvs()  │ -> │ Serial Protocol  │
│ validate()       │    │ key-value binary │    │ 115200 baud      │
└──────────────────┘    └──────────────────┘    └────────┬─────────┘
                                                         │
    ┌────────────────────────────────────────────────────┘
    ▼
┌──────────────────────────────────────────────────────────────┐
│ Protocol: RUVIEW_NVS (10 bytes magic) + version(1) + size(4) │
│           -> ACK <-                                          │
│           -> NVS data (256B chunks)                          │
│           -> SHA256 checksum                                 │
│           <- OK/ERR                                          │
└──────────────────────────────────────────────────────────────┘
```

**NVS 二进制格式** (provision.rs:249-342):
```
[key_len: u8][key: bytes][value_len: u16 LE][value: bytes]...
[0x00]  // end marker
```

### 3.3 协议与命令

#### 3.3.1 串口配置协议
| 命令 | 方向 | 格式 | 响应 |
|------|------|------|------|
| NVS Write | Host→ESP | `RUVIEW_NVS` + header + data | `ACK\n` → `OK`/`ERR` |
| NVS Read | Host→ESP | `RUVIEW_NVS_READ\n` | size(4) + data |
| NVS Erase | Host→ESP | `RUVIEW_NVS_ERASE\n` | `OK`/`ERR` |
| WiFi Config | Host→ESP | `wifi_config <ssid> <pass>\r\n` | `OK`/`saved` |

#### 3.3.2 HTTP API (OTA/WASM)
| 端点 | 方法 | 用途 |
|------|------|------|
| `http://<ip>:8032/ota/upload` | POST | 固件上传 (multipart/form-data) |
| `http://<ip>:8032/ota/status` | GET | OTA状态查询 |
| `http://<ip>:8033/wasm/list` | GET | 列出WASM模块 |
| `http://<ip>:8033/wasm/upload` | POST | 上传WASM模块 |
| `http://<ip>:8033/wasm/<id>/<action>` | POST | start/stop/unload/restart |

---

## 4. 关键代码路径与文件引用

### 4.1 Domain 层文件
```
rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/
├── mod.rs        # 模块导出 (pub mod config/firmware/node)
├── node.rs       # 133行 - 节点领域模型
├── config.rs     # 89行 - 配置领域模型
└── firmware.rs   # 77行 - 固件领域模型
```

### 4.2 调用方代码路径
```
src/
├── lib.rs           # 导出 domain 模块
├── state.rs         # 使用 DiscoveredNode, HealthStatus, Chip, MeshRole, DiscoveryMethod
│   └── DiscoveryState.nodes: Vec<DiscoveredNode>
└── commands/
    ├── discovery.rs  # 使用 node::* (DiscoveredNode, NodeRegistry, etc.)
    │   └── discover_nodes() -> Vec<DiscoveredNode>
    └── provision.rs  # 使用 config::ProvisioningConfig
        └── provision_node(), validate_config(), generate_mesh_configs()
```

### 4.3 关键代码引用映射

| Domain 类型 | 被引用位置 | 用途 |
|------------|-----------|------|
| `DiscoveredNode` | state.rs:10, discovery.rs:112 | 状态存储、发现结果 |
| `NodeRegistry` | discovery.rs:47 | MAC去重合并 |
| `MacAddress` | discovery.rs:51, state.rs:166 | HashMap键、测试数据 |
| `HealthStatus` | discovery.rs:124, state.rs:170 | 健康状态赋值 |
| `Chip` | discovery.rs:99, state.rs:172 | 芯片类型识别 |
| `MeshRole` | discovery.rs:107, state.rs:173 | Mesh角色识别 |
| `DiscoveryMethod` | discovery.rs:128, state.rs:174 | 发现方式标记 |
| `ProvisioningConfig` | provision.rs:32, state.rs (测试) | 配置参数传递 |
| `MeshConfig` | (定义但未在命令中使用) | 预留批量配置 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖
| 依赖 | 版本/来源 | 用途 |
|------|----------|------|
| serde | workspace | 所有领域类型的序列化/反序列化 |
| std::collections::HashMap | std | NodeRegistry 存储 |

### 5.2 外部 crate 依赖 (通过 Cargo.toml)
```toml
[dependencies]
serde = { workspace = true }          # 序列化
chrono = { version = "0.4", features = ["serde"] }  # 时间戳
mdns-sd = "0.11"                       # mDNS发现
flume = "0.11"                         # 通道通信
tokio-serial = "5.4"                   # 串口通信
reqwest = { version = "0.12", ... }    # HTTP客户端
sha2 = "0.10"                          # SHA256哈希
hmac = "0.12"                          # HMAC签名
sysinfo = "0.32"                       # 进程管理
futures = "0.3"                        # 异步流
tracing = "0.1"                        # 日志
uuid = { version = "1.0", ... }        # UUID生成
hex = "0.4"                            # 十六进制编码
regex = "1.10"                         # 正则解析
serialport = { workspace = true }      # 串口（WiFi配置）
```

### 5.3 Tauri 集成
- **命令注册**: `lib.rs:12-49` 将所有命令处理器注册到 Tauri 运行时
- **状态管理**: `AppState` 通过 `.manage()` 注入，包含 `DiscoveryState`
- **事件发射**: `flash-progress`, `ota-progress`, `batch-ota-progress` 用于UI更新

### 5.4 外部工具依赖
| 工具 | 用途 | 检查方式 |
|------|------|----------|
| `espflash` | 固件烧录 | `check_espflash()` |
| `sensing-server` | 感知服务器 | `find_server_binary()` |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 序列化兼容性风险
**问题**: `DiscoveredNode` 和 `ProvisioningConfig` 包含大量 `Option<T>` 字段，JSON序列化后字段缺失可能导致前端解析失败。

**代码位置**:
```rust
// config.rs:5-27 - 所有字段都是 Option
pub struct ProvisioningConfig {
    pub wifi_ssid: Option<String>,
    // ... 21 more Option fields
}
```

**缓解**: 使用 `#[serde(default)]` 和 `Default` 派生，但前端仍需处理 null。

#### 6.1.2 MAC 地址去重依赖
**问题**: `NodeRegistry` 依赖 MAC 地址作为唯一键，但 UDP 发现可能无法获取 MAC（`parse_beacon_response` 中 `mac` 是 `Option`）。

**代码位置**:
```rust
// discovery.rs:49-59
for node in mdns_nodes.unwrap_or_default() {
    if let Some(ref mac) = node.mac {  // 可能为 None，导致节点丢失
        registry.upsert(MacAddress::new(mac), node);
    }
}
```

**影响**: 无 MAC 的节点无法被注册，可能导致发现结果不完整。

#### 6.1.3 NVS 序列化无版本控制
**问题**: `serialize_nvs_config` 和 `deserialize_nvs_config` 使用硬编码键名，无版本字段。

**代码位置**:
```rust
// provision.rs:276-336 - 硬编码键名
write_str(&mut data, "wifi_ssid", ssid);
write_str(&mut data, "wifi_pass", pass);
// ... 更多硬编码键
```

**风险**: 配置格式变更时无法向后兼容。

#### 6.1.4 并发安全
**问题**: `NodeRegistry` 未实现 `Send`/`Sync`，且 discovery.rs 中通过 `spawn_blocking` 使用。

**代码位置**:
```rust
// discovery.rs:74 - 在 blocking task 中使用
let discovery_task = tokio::task::spawn_blocking(move || {
    let mut registry = NodeRegistry::new();  // 每个任务独立实例
    // ...
});
```

**当前状态**: 每个发现任务创建独立 Registry，无共享状态竞争问题，但全局状态更新需通过 `AppState` 锁。

### 6.2 边界限制

| 边界 | 限制值 | 代码位置 |
|------|--------|----------|
| 最大节点数 | 32 (Mesh) | provision.rs:225 `node_count > 32` |
| NVS 数据大小 | 4096 bytes | provision.rs:145 `nvs_size > 4096` |
| 串口波特率 | 115200 (配置) / 921600 (烧录) | provision.rs:9, flash.rs:49 |
| OTA 超时 | 120 秒 | ota.rs:18 |
| 发现超时 | 默认 3000 ms | discovery.rs:38 |
| 并发 OTA | 默认 1，可配置 | ota.rs:191 `max_concurrent` |

### 6.3 改进建议

#### 6.3.1 添加配置版本控制
```rust
// config.rs - 建议添加
pub const CONFIG_VERSION: u8 = 1;

#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct ProvisioningConfig {
    pub version: u8,  // 新增版本字段
    // ... existing fields
}
```

#### 6.3.2 增强 MAC 地址处理
```rust
// node.rs - 建议添加验证
impl MacAddress {
    pub fn is_valid(&self) -> bool {
        // 验证格式 "AA:BB:CC:DD:EE:FF"
        regex::Regex::new(r"^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$")
            .unwrap()
            .is_match(&self.0)
    }
}
```

#### 6.3.3 MeshConfig 完整实现
当前 `MeshConfig` 在 domain 中定义，但 `commands/provision.rs` 使用独立的 `generate_mesh_configs` 函数，未使用 `MeshConfig` 结构体。

**建议**: 统一使用 `MeshConfig` 作为批量配置入口：
```rust
// 替代 provision.rs:221-245 的独立函数
impl MeshConfig {
    pub fn generate_for_nodes(&self) -> Vec<ProvisioningConfig> { ... }
}
```

#### 6.3.4 添加领域事件
当前领域层无事件机制，建议添加：
```rust
// 新增 domain/events.rs
pub enum DomainEvent {
    NodeDiscovered(DiscoveredNode),
    NodeWentOffline(MacAddress),
    ConfigProvisioned(MacAddress),
    OtaCompleted { mac: MacAddress, version: String },
}
```

#### 6.3.5 固件实体与命令解耦
当前 `firmware.rs` 中的实体（`FlashSession`, `OtaSession`）在命令层未直接使用，而是使用独立的状态结构。

**建议**: 统一使用 domain 实体或移除未使用的定义。

### 6.4 测试覆盖

| 文件 | 测试位置 | 覆盖内容 |
|------|----------|----------|
| config.rs | provision.rs:467-493 | 序列化/反序列化、验证逻辑 |
| node.rs | discovery.rs:514-539 | Beacon解析、USB VID/PID检测 |
| firmware.rs | (无直接测试) | 需补充 |

**测试缺口**: `firmware.rs` 中的实体类型无单元测试。

---

## 7. 总结

`domain` 模块作为 wifi-densepose-desktop crate 的核心领域层，定义了 ESP32 CSI 节点管理系统的关键业务实体。其设计遵循 DDD 原则，通过 `NodeRegistry` 聚合根管理节点生命周期，通过 `ProvisioningConfig` 封装配置逻辑。

**核心优势**:
- 类型安全：使用强类型枚举（`Chip`, `MeshRole`, `HealthStatus`）避免魔法值
- 序列化友好：所有类型实现 `Serialize`/`Deserialize`，便于前后端通信
- 验证内聚：`ProvisioningConfig::validate()` 封装业务规则验证

**主要改进空间**:
- 配置版本控制缺失
- `MeshConfig` 未在命令层使用
- `firmware.rs` 实体与命令层状态结构重复
- MAC 地址可选性导致去重不可靠

---

*研究文档生成时间: 2026-04-05*
*研究范围: rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/*
*关联文件: lib.rs, state.rs, commands/*.rs, Cargo.toml*
