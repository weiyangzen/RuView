# node.rs 研究文档

## 场景与职责

`node.rs` 是 WiFi DensePose Desktop 应用的**节点域模型层**，负责定义 ESP32 CSI 节点的核心领域概念。该模块的核心职责包括：

1. **MAC 地址值对象**：提供类型安全的 MAC 地址封装
2. **节点健康状态**：定义节点的在线状态枚举
3. **芯片类型**：支持多种 ESP32 变体（ESP32/S2/S3/C3/C6）
4. **Mesh 角色**：定义节点在 Mesh 网络中的角色
5. **发现方法**：记录节点是如何被发现的
6. **节点能力**：声明节点支持的特性（WASM/OTA/CSI）
7. **节点注册表**：聚合根，管理所有发现的节点

该模块是**节点发现和管理功能的核心数据层**，被 discovery、state 等模块广泛使用。

## 功能点目的

### 1. MacAddress - MAC 地址值对象

类型安全的 MAC 地址封装，避免字符串误用：

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct MacAddress(pub String);
```

- 实现 `Display` trait 用于格式化输出
- 实现 `Hash` 支持作为 HashMap 键
- 实现 `PartialEq`/`Eq` 支持相等比较

### 2. HealthStatus - 健康状态

节点在线状态的三态枚举：

```rust
pub enum HealthStatus {
    Online,    // 在线
    Offline,   // 离线
    Degraded,  // 性能降级
}
```

默认值为 `Offline`。

### 3. Chip - 芯片类型

支持的 ESP32 变体：

```rust
pub enum Chip {
    Esp32,     // 原始 ESP32 双核
    Esp32s2,   // 单核 + USB OTG
    Esp32s3,   // 双核 + USB OTG + AI 加速
    Esp32c3,   // RISC-V 单核
    Esp32c6,   // RISC-V + WiFi 6 + Thread
}
```

默认值为 `Esp32`。

### 4. MeshRole - Mesh 角色

节点在 Mesh 网络中的角色：

```rust
pub enum MeshRole {
    Coordinator,  // 协调器（网关）
    Node,         // 普通节点（默认）
    Aggregator,   // 聚合器
}
```

### 5. DiscoveryMethod - 发现方法

节点被发现的方式：

```rust
pub enum DiscoveryMethod {
    Mdns,       // mDNS 服务发现（默认）
    UdpProbe,   // UDP 广播探测
    HttpSweep,  // HTTP 扫描
    Manual,     // 手动添加
}
```

### 6. NodeCapabilities - 节点能力

声明节点支持的特性：

```rust
pub struct NodeCapabilities {
    pub wasm: bool,  // 支持 WASM 运行时
    pub ota: bool,   // 支持 OTA 更新
    pub csi: bool,   // 支持 CSI 采集
}
```

### 7. DiscoveredNode - 发现的节点

完整的节点信息结构：

| 字段 | 类型 | 用途 |
|------|------|------|
| `ip` | `String` | 节点 IP 地址 |
| `mac` | `Option<String>` | MAC 地址 |
| `hostname` | `Option<String>` | 主机名 |
| `node_id` | `u8` | 节点 ID |
| `firmware_version` | `Option<String>` | 固件版本 |
| `health` | `HealthStatus` | 健康状态 |
| `last_seen` | `String` | 最后发现时间（RFC3339） |
| `chip` | `Chip` | 芯片类型 |
| `mesh_role` | `MeshRole` | Mesh 角色 |
| `discovery_method` | `DiscoveryMethod` | 发现方法 |
| `tdm_slot`/`tdm_total` | `Option<u8>` | TDM 时隙信息 |
| `edge_tier` | `Option<u8>` | 边缘层级 |
| `uptime_secs` | `Option<u64>` | 运行时间（秒） |
| `capabilities` | `Option<NodeCapabilities>` | 能力声明 |
| `friendly_name` | `Option<String>` | 友好名称 |
| `notes` | `Option<String>` | 备注 |

### 8. NodeRegistry - 节点注册表

聚合根，管理所有发现的节点：

```rust
pub struct NodeRegistry {
    nodes: std::collections::HashMap<MacAddress, DiscoveredNode>,
}
```

提供的方法：
- `new()` - 创建空注册表
- `upsert(mac, node)` - 插入或更新节点（按 MAC 去重）
- `get(mac)` - 按 MAC 获取节点
- `all()` - 获取所有节点列表
- `len()` - 节点数量
- `is_empty()` - 是否为空

## 具体技术实现

### MAC 地址实现

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct MacAddress(pub String);

impl MacAddress {
    pub fn new(addr: impl Into<String>) -> Self {
        Self(addr.into())
    }
}

impl std::fmt::Display for MacAddress {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}", self.0)
    }
}
```

### 枚举序列化

所有枚举使用 `#[serde(rename_all = "lowercase")]` 或 `snake_case`：

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize, Default)]
#[serde(rename_all = "lowercase")]
pub enum Chip {
    #[default]
    Esp32,
    Esp32s2,
    // ...
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize, Default)]
#[serde(rename_all = "snake_case")]
pub enum DiscoveryMethod {
    #[default]
    Mdns,
    UdpProbe,
    // ...
}
```

### 节点注册表实现

```rust
#[derive(Debug, Default)]
pub struct NodeRegistry {
    nodes: std::collections::HashMap<MacAddress, DiscoveredNode>,
}

impl NodeRegistry {
    pub fn new() -> Self {
        Self::default()
    }

    /// 插入或更新节点（按 MAC 去重）
    pub fn upsert(&mut self, mac: MacAddress, node: DiscoveredNode) {
        self.nodes.insert(mac, node);
    }

    pub fn get(&self, mac: &MacAddress) -> Option<&DiscoveredNode> {
        self.nodes.get(mac)
    }

    pub fn all(&self) -> Vec<&DiscoveredNode> {
        self.nodes.values().collect()
    }

    pub fn len(&self) -> usize {
        self.nodes.len()
    }

    pub fn is_empty() -> bool {
        self.nodes.is_empty()
    }
}
```

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/node.rs`

### 调用方（使用者）

| 文件 | 使用方式 |
|------|----------|
| `src/commands/discovery.rs:11` | `use crate::domain::node::{Chip, DiscoveredNode, DiscoveryMethod, HealthStatus, MacAddress, MeshRole, NodeCapabilities, NodeRegistry};` |
| `src/state.rs:5` | `use crate::domain::node::DiscoveredNode;` |
| `src/state.rs:170-174` | 直接使用 `HealthStatus`, `Chip`, `MeshRole`, `DiscoveryMethod` |
| `tests/api_integration.rs:119,273,289,306,372,413` | 测试中使用各种类型 |

### 模块入口
- `src/domain/mod.rs`：`pub mod node;`

### 库入口
- `src/lib.rs`：通过 `pub mod domain;` 暴露

## 依赖与外部交互

### 外部依赖
| Crate | 用途 |
|-------|------|
| `serde` | 序列化/反序列化支持 |

### 与 discovery.rs 的交互

```rust
// discovery.rs 使用 NodeRegistry 合并 mDNS 和 UDP 发现结果
let mut registry = NodeRegistry::new();

for node in mdns_nodes.unwrap_or_default() {
    if let Some(ref mac) = node.mac {
        registry.upsert(MacAddress::new(mac), node);
    }
}

for node in udp_nodes.unwrap_or_default() {
    if let Some(ref mac) = node.mac {
        registry.upsert(MacAddress::new(mac), node);
    }
}

let nodes: Vec<DiscoveredNode> = registry.all().into_iter().cloned().collect();
```

### 与 state.rs 的交互

```rust
// state.rs 存储发现的节点
pub struct DiscoveryState {
    pub nodes: Vec<DiscoveredNode>,
    pub last_discovery: Option<Instant>,
}
```

## 风险、边界与改进建议

### 当前风险

1. **MAC 地址格式未验证**
   - `MacAddress` 接受任意字符串，不验证格式
   - 建议：增加格式验证（如正则 `^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$`）

2. **时间戳格式依赖**
   - `last_seen` 使用 `String` 存储 RFC3339 格式
   - 建议：使用 `chrono::DateTime<Utc>` 类型

3. **NodeRegistry 非线程安全**
   - 使用标准 `HashMap`，非并发安全
   - 当前通过 `state.rs` 的 `Mutex` 保护，但注册表本身可改进

4. **缺少节点过期机制**
   - 节点一旦注册不会自动移除
   - 建议：增加 `last_seen` 时间检查和过期清理

### 边界情况

| 场景 | 当前行为 |
|------|----------|
| 相同 MAC 多次 upsert | 后入覆盖先入（符合预期） |
| `mac` 为 None 的节点 | 无法注册到 NodeRegistry |
| `all()` 返回空 Vec | 注册表为空时正常返回 |
| 序列化未知枚举值 | serde 反序列化失败 |

### 改进建议

1. **MAC 地址验证**：
   ```rust
   impl MacAddress {
       pub fn new(addr: impl Into<String>) -> Result<Self, String> {
           let addr = addr.into();
           if Self::is_valid(&addr) {
               Ok(Self(addr))
           } else {
               Err(format!("Invalid MAC address: {}", addr))
           }
       }
       
       fn is_valid(addr: &str) -> bool {
           regex::Regex::new(r"^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$")
               .unwrap()
               .is_match(addr)
       }
   }
   ```

2. **时间戳类型化**：
   ```rust
   use chrono::{DateTime, Utc};
   
   pub struct DiscoveredNode {
       // ...
       pub last_seen: DateTime<Utc>,  // 替代 String
       // ...
   }
   ```

3. **节点过期检查**：
   ```rust
   impl NodeRegistry {
       pub fn remove_stale(&mut self, max_age: Duration) {
           let now = Utc::now();
           self.nodes.retain(|_, node| {
               let last_seen = DateTime::parse_from_rfc3339(&node.last_seen).unwrap();
               now.signed_duration_since(last_seen) < max_age
           });
       }
   }
   ```

4. **并发安全改进**：
   ```rust
   use std::sync::RwLock;
   
   pub struct NodeRegistry {
       nodes: RwLock<HashMap<MacAddress, DiscoveredNode>>,
   }
   ```

5. **增加节点统计**：
   ```rust
   impl NodeRegistry {
       pub fn count_by_health(&self, status: HealthStatus) -> usize {
           self.nodes.values()
               .filter(|n| n.health == status)
               .count()
       }
       
       pub fn online_count(&self) -> usize {
           self.count_by_health(HealthStatus::Online)
       }
   }
   ```

### 测试覆盖

测试位于 `tests/api_integration.rs`：

| 测试函数 | 覆盖内容 |
|----------|----------|
| `test_health_status_variants` | HealthStatus 序列化 |
| `test_discovery_method_variants` | DiscoveryMethod 序列化 |
| `test_mesh_role_variants` | MeshRole 序列化 |
| `test_node_registry` | NodeRegistry 基本操作 |
| `test_mac_address` | MacAddress 创建和显示 |
| `test_chip_variants` | Chip 枚举测试 |

建议增加：
- MAC 地址验证测试
- 节点过期逻辑测试
- 并发安全测试
