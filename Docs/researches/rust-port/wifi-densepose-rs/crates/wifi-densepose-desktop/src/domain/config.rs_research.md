# config.rs 研究文档

## 场景与职责

`config.rs` 是 WiFi DensePose Desktop 应用的**配置域模型层**，负责定义和管理 ESP32 CSI 节点的配置数据结构。该模块的核心职责包括：

1. **NVS 配置定义**：定义 ESP32 固件所需的非易失性存储（NVS）配置结构
2. **配置验证**：实现配置不变量验证逻辑，确保配置数据的有效性
3. **Mesh 网络配置**：支持多节点 Mesh 网络的批量配置生成
4. **序列化支持**：通过 serde 实现配置的序列化/反序列化，支持 JSON 等格式

该模块是固件配置与桌面应用之间的**数据契约层**，确保配置数据在串口烧录、OTA 更新等场景下的一致性。

## 功能点目的

### 1. ProvisioningConfig - 单节点配置

定义 ESP32 节点的完整配置参数集，映射到固件的 `nvs_config_t` 结构：

| 字段 | 类型 | 用途 |
|------|------|------|
| `wifi_ssid` | `Option<String>` | WiFi 网络 SSID |
| `wifi_password` | `Option<String>` | WiFi 密码 |
| `target_ip` | `Option<String>` | 目标服务器 IP |
| `target_port` | `Option<u16>` | 目标服务器端口 |
| `node_id` | `Option<u8>` | 节点唯一标识 |
| `tdm_slot`/`tdm_total` | `Option<u8>` | TDM 时隙分配 |
| `edge_tier` | `Option<u8>` | 边缘计算层级 |
| `presence_thresh`/`fall_thresh` | `Option<u16>` | 存在检测/跌倒检测阈值 |
| `vital_window`/`vital_interval_ms` | `Option<u16>` | 生命体征检测窗口和间隔 |
| `top_k_count` | `Option<u8>` | Top-K 算法参数 |
| `hop_count`/`channel_list` | `Option<u8>`/`Option<Vec<u8>>` | 信道跳频配置 |
| `dwell_ms` | `Option<u32>` | 信道停留时间 |
| `power_duty` | `Option<u8>` | 电源占空比 |
| `wasm_max_modules`/`wasm_verify` | `Option<u8>`/`Option<bool>` | WASM 运行时配置 |
| `ota_psk` | `Option<String>` | OTA 预共享密钥 |

### 2. 配置验证 (validate)

实现三项关键不变量检查：
- **TDM 时隙验证**：`tdm_slot < tdm_total`（时隙必须在总数范围内）
- **信道列表验证**：`channel_list.len() == hop_count`（信道数量匹配跳频数）
- **电源占空比验证**：`10 <= power_duty <= 100`（占空比在有效范围内）

### 3. MeshConfig - 批量配置

支持多节点 Mesh 网络的配置管理：
- `common`: 所有节点共享的基础配置
- `nodes`: 每个节点的特定覆盖（端口、节点ID、TDM时隙）
- `config_for_node()`: 合并通用配置与节点特定配置

## 具体技术实现

### 数据结构定义

```rust
// 使用 serde 派生宏实现序列化
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct ProvisioningConfig {
    pub wifi_ssid: Option<String>,
    // ... 其他字段
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MeshConfig {
    pub common: ProvisioningConfig,
    pub nodes: Vec<MeshNodeEntry>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MeshNodeEntry {
    pub port: String,      // 串口路径
    pub node_id: u8,       // 节点ID
    pub tdm_slot: u8,      // TDM时隙
}
```

### 验证逻辑实现

```rust
pub fn validate(&self) -> Result<(), String> {
    // TDM 时隙范围检查
    if let (Some(slot), Some(total)) = (self.tdm_slot, self.tdm_total) {
        if slot >= total {
            return Err(format!("tdm_slot ({}) must be less than tdm_total ({})"));
        }
    }
    // 信道列表长度检查
    if let (Some(ref channels), Some(hops)) = (&self.channel_list, self.hop_count) {
        if channels.len() != hops as usize {
            return Err(format!("channel_list length ({}) must equal hop_count ({})"));
        }
    }
    // 电源占空比范围检查
    if let Some(duty) = self.power_duty {
        if !(10..=100).contains(&duty) {
            return Err(format!("power_duty ({}) must be between 10 and 100"));
        }
    }
    Ok(())
}
```

### Mesh 配置生成

```rust
pub fn config_for_node(&self, entry: &MeshNodeEntry) -> ProvisioningConfig {
    let mut cfg = self.common.clone();
    cfg.node_id = Some(entry.node_id);
    cfg.tdm_slot = Some(entry.tdm_slot);
    cfg.tdm_total = Some(self.nodes.len() as u8);
    cfg
}
```

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/RuView/rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/config.rs`

### 调用方（使用者）
| 文件 | 使用方式 |
|------|----------|
| `src/commands/provision.rs` | `use crate::domain::config::ProvisioningConfig;` 用于串口配置烧录 |
| `src/commands/provision.rs:35` | `config.validate()?` 调用验证 |
| `src/commands/provision.rs:38` | `serialize_nvs_config(&config)` 序列化为 NVS 格式 |
| `src/commands/provision.rs:221-245` | `generate_mesh_configs()` 生成批量配置 |

### 模块入口
- `src/domain/mod.rs`：`pub mod config;`

### 库入口
- `src/lib.rs`：通过 `pub mod domain;` 暴露

## 依赖与外部交互

### 外部依赖
| Crate | 用途 |
|-------|------|
| `serde` | 序列化/反序列化支持（`Serialize`/`Deserialize` derive） |

### 固件契约
- 配置结构映射到固件的 `nvs_config_t` 结构
- 序列化格式需与固件 NVS 解析逻辑兼容

### 序列化格式
- JSON（通过 serde_json）用于前端通信
- 自定义二进制格式（在 provision.rs 中实现）用于 NVS 烧录

## 风险、边界与改进建议

### 当前风险

1. **验证不完整**
   - 仅验证 3 个字段，其他字段（如 WiFi SSID 长度、IP 格式）未验证
   - 建议：增加更多字段的格式验证

2. **Option 过度使用**
   - 所有字段都是 `Option<T>`，可能导致配置不完整
   - 建议：核心字段（如 `wifi_ssid`, `node_id`）应使用非 Option 类型

3. **Mesh 配置限制**
   - `tdm_total` 使用 `u8`，最大支持 255 个节点
   - 实际场景可能足够，但需文档说明

4. **序列化兼容性**
   - 与固件的 NVS 格式契约未在类型系统中强制保证
   - 建议：增加版本字段或兼容性测试

### 边界情况

| 场景 | 行为 |
|------|------|
| `tdm_slot == tdm_total` | 验证失败（必须小于） |
| `channel_list.len() != hop_count` | 验证失败 |
| `power_duty = 5` 或 `105` | 验证失败（超出 10-100 范围） |
| 空 MeshConfig.nodes | 生成配置时 `tdm_total = 0` |

### 改进建议

1. **增强验证**：
   ```rust
   // 建议增加
   - WiFi SSID 长度检查 (1-32)
   - WiFi 密码长度检查 (8-63 for WPA2)
   - IP 地址格式验证
   - 信道列表值范围检查 (1-14 for 2.4GHz)
   ```

2. **配置版本控制**：
   ```rust
   pub struct ProvisioningConfig {
       pub version: u8,  // 用于固件兼容性检查
       // ...
   }
   ```

3. **Builder 模式**：
   - 对于复杂配置，提供 Builder API 确保必填字段

4. **文档完善**：
   - 每个字段的详细说明和单位（如 `dwell_ms` 是毫秒）
   - 固件版本兼容性矩阵

### 测试覆盖
- 单元测试位于 `src/commands/provision.rs` 的 `#[cfg(test)]` 模块
- 测试用例：`test_config_validation` 验证 TDM 时隙检查
