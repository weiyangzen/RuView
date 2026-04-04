# wifi-densepose-config 模块研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-config/src/lib.rs`  
**研究范围**: 代码、配置、依赖关系、调用方、被调用方  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`wifi-densepose-config` 是 WiFi-DensePose Rust 工作空间中的一个**配置管理桩模块（Stub Crate）**。根据 ADR-001 工作空间架构设计，该 crate 的职责是提供统一的配置管理层，负责合并来自环境变量、TOML/YAML 配置文件和 CLI 参数的配置值到强类型的 Rust 结构中。

### 1.2 当前状态

**当前状态**: 空桩实现（Empty Stub）

- 源码文件 `src/lib.rs` 仅包含单行文档注释：`//! WiFi-DensePose configuration (stub)`
- `Cargo.toml` 中未声明任何依赖项（`[dependencies]` 为空）
- 该 crate 目前**未被任何其他 crate 实际依赖或使用**

### 1.3 架构角色

在工作空间架构中的角色：

```
┌─────────────────────────────────────────────────────────────────┐
│                    WiFi-DensePose Workspace                      │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │   CLI/APP    │  │   API/Server │  │   Sensing Server     │   │
│  │  (consumers) │  │  (consumers) │  │   (consumers)        │   │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘   │
│         │                 │                     │               │
│         └─────────────────┼─────────────────────┘               │
│                           ▼                                     │
│              ┌────────────────────────┐                         │
│              │ wifi-densepose-config  │  ← 本研究对象            │
│              │    (配置管理桩)         │                         │
│              └────────────────────────┘                         │
│                           │                                     │
│         ┌─────────────────┼─────────────────┐                   │
│         ▼                 ▼                 ▼                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │    Core     │  │   Signal    │  │     NN      │             │
│  │  (types)    │  │(processing) │  │ (inference) │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

### 1.4 预期职责（根据 ADR-001 和 README）

| 职责领域 | 预期功能 |
|---------|---------|
| 多源配置加载 | 合并 `.env`、TOML、YAML、环境变量，定义优先级 |
| 类型化配置 | 为 Server、Signal Processing、NN、Hardware、Database 提供强类型配置结构 |
| 配置验证 | Schema 验证，启动时提供人类可读的错误信息 |
| 热重载 | 监听配置文件变更，通知依赖服务 |
| 多环境支持 | 支持 `development`、`production`、`testing` 等命名配置 |
| 敏感信息过滤 | 在日志和调试输出中脱敏 API 密钥、数据库密码等 |

---

## 2. 功能点目的

### 2.1 规划中的配置结构

根据 `README.md`，预期支持的配置结构如下：

```toml
# config.toml

[server]
bind_address = "0.0.0.0:3000"
websocket_path = "/ws/poses"

[signal]
sample_rate = 100
subcarrier_count = 56
hampel_window = 5

[nn]
model_path = "./models/densepose.rvf"
backend = "ort"        # ort | candle | tch
batch_size = 8

[hardware]
esp32_udp_port = 5005
serial_baud = 921600

[database]
url = "sqlite://data/wifi-densepose.db"
max_connections = 5
```

### 2.2 与现有配置实现的对比

当前工作空间中的其他 crate 已实现各自的配置管理，形成**配置碎片化**现状：

| Crate | 配置实现 | 配置来源 |
|-------|---------|---------|
| `wifi-densepose-core` | `SignalProcessorConfig`, `InferenceConfig` | 代码内定义（traits.rs） |
| `wifi-densepose-train` | `TrainingConfig` | JSON 文件 + 代码默认（config.rs） |
| `wifi-densepose-mat` | `DisasterConfig` | Builder 模式（lib.rs） |
| `wifi-densepose-desktop` | `ProvisioningConfig`, `MeshConfig` | 序列化 + 验证（domain/config.rs） |
| `wifi-densepose-sensing-server` | CLI Args (`Args` struct) | clap 派生宏（main.rs） |

### 2.3 配置碎片化问题

当前各 crate 的配置实现存在以下问题：

1. **重复定义**: `SignalProcessorConfig` 在 `core/src/traits.rs` 和预期在 `config` 中重复
2. **不一致的验证**: 有的用 `validate()` 方法，有的用 clap 验证，有的无验证
3. **无统一加载**: 各 crate 自行处理配置源（CLI、文件、环境变量）
4. **无热重载支持**: 所有配置均为启动时加载
5. **敏感信息处理不一致**: 无统一脱敏机制

---

## 3. 具体技术实现

### 3.1 当前实现

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-config/src/lib.rs`

```rust
//! WiFi-DensePose configuration (stub)
```

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-config/Cargo.toml`

```toml
[package]
name = "wifi-densepose-config"
version.workspace = true
edition.workspace = true
description = "Configuration management for WiFi-DensePose"
license.workspace = true
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true
documentation.workspace = true
keywords = ["wifi", "configuration", "densepose", "settings", "toml"]
categories = ["config", "science"]
readme = "README.md"

[dependencies]
# 空 - 无依赖
```

### 3.2 工作空间依赖分析

**文件**: `rust-port/wifi-densepose-rs/Cargo.toml`（workspace 根）

```toml
[workspace.dependencies]
# Configuration
config = "0.14"      # 未在 wifi-densepose-config 中使用
dotenvy = "0.15"     # 未在 wifi-densepose-config 中使用
envy = "0.4"         # 未在 wifi-densepose-config 中使用
```

工作空间已预留配置相关依赖，但 `wifi-densepose-config` 尚未使用。

### 3.3 其他 crate 的配置实现参考

#### 3.3.1 Core Crate - SignalProcessorConfig

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-core/src/traits.rs`（第 24-56 行）

```rust
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Deserialize, serde::Serialize))]
pub struct SignalProcessorConfig {
    pub buffer_size: usize,          // 默认: 64
    pub sample_rate_hz: f64,         // 默认: 1000.0
    pub apply_noise_filter: bool,    // 默认: true
    pub filter_cutoff_hz: f64,       // 默认: 50.0
    pub normalize_amplitude: bool,   // 默认: true
    pub unwrap_phase: bool,          // 默认: true
    pub window_function: WindowFunction, // 默认: Hann
}
```

#### 3.3.2 Train Crate - TrainingConfig

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-train/src/config.rs`

完整实现包含：
- 数据/信号配置：`num_subcarriers`, `native_subcarriers`, `num_antennas_tx/rx`, `window_frames`
- 模型配置：`num_keypoints`, `num_body_parts`, `backbone_channels`
- 优化配置：`batch_size`, `learning_rate`, `weight_decay`, `num_epochs`
- 损失权重：`lambda_kp`, `lambda_dp`, `lambda_tr`
- 验证/检查点：`val_every_epochs`, `early_stopping_patience`
- 设备配置：`use_gpu`, `gpu_device_id`, `num_workers`
- 可复现性：`seed`

关键方法：
- `from_json(path)` / `to_json(path)`: JSON 序列化
- `validate()`: 17 项配置验证规则
- `needs_subcarrier_interp()`: 判断是否需要子载波插值

#### 3.3.3 MAT Crate - DisasterConfig

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-mat/src/lib.rs`（第 202-289 行）

```rust
pub struct DisasterConfig {
    pub disaster_type: DisasterType,
    pub sensitivity: f64,              // 0.0-1.0，默认 0.8
    pub confidence_threshold: f64,     // 默认 0.5
    pub max_depth: f64,                // 默认 5.0 米
    pub scan_interval_ms: u64,         // 默认 500
    pub continuous_monitoring: bool,   // 默认 true
    pub alert_config: AlertConfig,
}
```

使用 Builder 模式：
```rust
let config = DisasterConfig::builder()
    .disaster_type(DisasterType::Earthquake)
    .sensitivity(0.9)
    .build();
```

#### 3.3.4 Desktop Crate - ProvisioningConfig

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-desktop/src/domain/config.rs`

```rust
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
    pub dwell_ms: Option<u32>,
    pub power_duty: Option<u8>,
    pub wasm_max_modules: Option<u8>,
    pub wasm_verify: Option<bool>,
    pub ota_psk: Option<String>,
}
```

包含验证方法 `validate()`，检查：
- `tdm_slot < tdm_total`
- `channel_list.len() == hop_count`
- `10 <= power_duty <= 100`

#### 3.3.5 Sensing Server - CLI Args

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-sensing-server/src/main.rs`（第 66-164 行）

使用 `clap` 派生宏定义 20+ 个 CLI 参数：

```rust
#[derive(Parser, Debug)]
struct Args {
    #[arg(long, default_value = "8080")]
    http_port: u16,
    
    #[arg(long, default_value = "8765")]
    ws_port: u16,
    
    #[arg(long, default_value = "5005")]
    udp_port: u16,
    
    #[arg(long, default_value = "127.0.0.1", env = "SENSING_BIND_ADDR")]
    bind_addr: String,
    
    // ... 更多参数
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本模块文件

| 文件路径 | 行数 | 说明 |
|---------|------|------|
| `src/lib.rs` | 1 | 空桩实现 |
| `Cargo.toml` | 14 | 包定义，无依赖 |
| `README.md` | 89 | 规划文档 |

### 4.2 相关配置文件

| 文件路径 | 说明 |
|---------|------|
| `../../Cargo.toml` | Workspace 根配置，定义共享依赖 |
| `../../docs/adr/ADR-001-workspace-structure.md` | 架构决策记录 |

### 4.3 依赖方（调用方）

**当前无 crate 依赖 `wifi-densepose-config`**

搜索验证：
```bash
$ grep -r "wifi-densepose-config" --include="*.toml" --include="*.rs" ..
../Cargo.lock        # 仅锁定条目
../Cargo.toml        # workspace.members 列表
../docs/adr/ADR-001-workspace-structure.md  # 架构文档
../wifi-densepose-config/README.md          # 自身 README
../wifi-densepose-config/Cargo.toml         # 自身 Cargo.toml
```

### 4.4 被依赖方（被调用方）

**当前无被调用代码**

### 4.5 配置相关实现参考文件

| 文件路径 | 用途 |
|---------|------|
| `../wifi-densepose-core/src/traits.rs` | `SignalProcessorConfig`, `InferenceConfig` |
| `../wifi-densepose-core/src/types.rs` | 核心类型定义 |
| `../wifi-densepose-train/src/config.rs` | `TrainingConfig` 完整实现 |
| `../wifi-densepose-mat/src/lib.rs` | `DisasterConfig` Builder 模式 |
| `../wifi-densepose-desktop/src/domain/config.rs` | `ProvisioningConfig`, `MeshConfig` |
| `../wifi-densepose-sensing-server/src/main.rs` | CLI Args 定义 |

---

## 5. 依赖与外部交互

### 5.1 当前依赖

**无依赖**（`[dependencies]` 为空）

### 5.2 工作空间预留的依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `config` | 0.14 | 分层配置加载（文件 + 环境变量） |
| `dotenvy` | 0.15 | .env 文件加载 |
| `envy` | 0.4 | 环境变量到结构体映射 |
| `serde` | 1.0 | 序列化/反序列化 |
| `thiserror` | 1.0 | 错误处理 |
| `anyhow` | 1.0 | 错误处理 |

### 5.3 预期依赖关系图

```
wifi-densepose-config
├── config (外部 crate)
├── dotenvy (外部 crate)
├── envy (外部 crate)
├── serde (workspace)
├── thiserror (workspace)
└── wifi-densepose-core (内部 crate，用于类型)
    └── types, error
```

### 5.4 消费者依赖关系（预期）

```
wifi-densepose-cli ──────┐
wifi-densepose-api ──────┼──► wifi-densepose-config
wifi-densepose-mat ──────┤
wifi-densepose-sensing-server ──┘
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险等级 | 风险描述 | 影响 |
|---------|---------|------|
| **高** | 配置碎片化导致维护困难 | 各 crate 配置重复、不一致 |
| **高** | 敏感信息（密码、API Key）可能泄露 | 无统一脱敏机制 |
| **中** | 配置验证逻辑分散 | 启动失败时难以定位问题 |
| **中** | 无热重载支持 | 配置变更需重启服务 |
| **低** | 空桩 crate 占用 workspace 资源 | 编译时间、命名空间 |

### 6.2 边界情况

1. **配置优先级冲突**: 环境变量 vs 配置文件 vs CLI 参数
2. **跨平台路径处理**: Windows/Linux 配置文件路径差异
3. **敏感信息注入**: 密钥管理服务（KMS）集成
4. **配置版本迁移**: 旧版本配置文件的兼容性
5. **并发配置访问**: 热重载时的线程安全

### 6.3 改进建议

#### 6.3.1 短期改进（保持向后兼容）

1. **整合现有配置结构**
   - 将 `TrainingConfig`, `DisasterConfig`, `ProvisioningConfig` 迁移到本 crate
   - 保持原有 API 不变，通过 re-export 提供兼容性

2. **实现基础配置加载**
   ```rust
   // 建议实现
   pub struct AppConfig {
       pub server: ServerConfig,
       pub signal: SignalConfig,
       pub nn: NnConfig,
       pub hardware: HardwareConfig,
       pub database: DatabaseConfig,
   }
   
   impl AppConfig {
       pub fn load() -> Result<Self, ConfigError> {
           // 分层加载：默认值 < 配置文件 < 环境变量 < CLI
       }
   }
   ```

3. **统一验证框架**
   - 实现 `Validate` trait（参考 `wifi-densepose-core/src/traits.rs` 第 560-568 行）
   - 集中所有配置验证逻辑

#### 6.3.2 中期改进

1. **热重载支持**
   - 使用 `notify` crate 监听文件变更
   - 实现配置变更事件广播
   - 消费者订阅配置变更通知

2. **敏感信息处理**
   ```rust
   #[derive(Debug, Clone)]
   pub struct Secret<T>(T);
   
   impl<T> std::fmt::Debug for Secret<T> {
       fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
           write!(f, "[REDACTED]")
       }
   }
   ```

3. **配置文档生成**
   - 从代码生成配置文档
   - 提供配置示例生成工具

#### 6.3.3 长期改进

1. **配置 Schema 版本化**
   - 支持配置迁移脚本
   - 自动检测并升级旧配置

2. **远程配置支持**
   - 从配置中心（Consul/etcd）加载
   - 支持动态配置推送

3. **配置审计日志**
   - 记录配置变更历史
   - 支持配置回滚

### 6.4 实现优先级建议

```
P0 (立即):
  - 实现 AppConfig 结构
  - 实现分层配置加载（config crate）
  - 添加基础验证

P1 (近期):
  - 迁移现有配置到本 crate
  - 实现敏感信息脱敏
  - 添加配置文档

P2 (中期):
  - 热重载支持
  - 配置变更通知机制

P3 (长期):
  - 远程配置支持
  - 配置审计日志
```

---

## 7. 附录

### 7.1 相关 ADR

- **ADR-001**: Workspace Structure - 定义本 crate 的架构角色
- **ADR-022**: ESP32 CSI Binary Frame - 涉及硬件配置
- **ADR-039**: ESP32 Edge Vitals - 涉及边缘节点配置

### 7.2 参考文档

- [config crate 文档](https://docs.rs/config)
- [dotenvy crate 文档](https://docs.rs/dotenvy)
- [envy crate 文档](https://docs.rs/envy)

### 7.3 测试建议

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_config_loading_priority() {
        // 测试优先级：默认值 < 文件 < 环境变量 < CLI
    }

    #[test]
    fn test_config_validation() {
        // 测试无效配置被拒绝
    }

    #[test]
    fn test_secret_redaction() {
        // 测试敏感信息脱敏
    }
}
```

---

**文档结束**
