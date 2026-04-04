# wifi-densepose-config Crate 研究文档

**研究对象**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-config/src/lib.rs`  
**研究范围**: 代码、配置、依赖关系、调用方/被调用方上下文  
**执行器**: kimi (k2p5)  
**研究日期**: 2026-04-05

---

## 1. 场景与职责

### 1.1 定位与角色

`wifi-densepose-config` 是 WiFi-DensePose Rust 工作空间中的**配置管理专用 crate**，位于 workspace 架构的第 6 号位置（ADR-001 定义）。根据架构决策记录，其设计职责为：

> **Configuration loading and validation** - 负责配置的加载与验证

### 1.2 当前状态

该 crate 目前处于 **Stub（占位）状态**，仅包含一个文档注释：

```rust
//! WiFi-DensePose configuration (stub)
```

这意味着：
- 无实际功能实现
- 无导出类型/函数
- 无测试代码
- 仅作为 workspace 结构占位符存在

### 1.3 架构上下文

```
Workspace: wifi-densepose-rs
├── wifi-densepose-core      # 核心类型与 traits (被依赖)
├── wifi-densepose-signal    # 信号处理 (被依赖)
├── wifi-densepose-nn        # 神经网络 (被依赖)
├── wifi-densepose-api       # REST API (被依赖)
├── wifi-densepose-db        # 数据库层 (被依赖)
├── wifi-densepose-config    # ← 本 crate (当前 stub)
├── wifi-densepose-hardware  # 硬件抽象
├── wifi-densepose-wasm      # WASM 绑定
└── wifi-densepose-cli       # CLI 应用
```

### 1.4 设计意图

根据 README.md 中的规划，该 crate 预期承担以下职责：

1. **多源配置合并** - 从 `.env`、TOML/YAML 文件、环境变量、CLI 参数加载配置
2. **强类型配置结构** - 为 server、signal processing、neural network、hardware、database 提供类型化配置
3. **配置验证** - 启动时的 schema 验证与可读错误信息
4. **热重载** - 监听配置文件变更并通知依赖服务
5. **Profile 支持** - `development`/`production`/`testing` 多环境配置
6. **敏感信息过滤** - 日志中脱敏 API keys、数据库密码等

---

## 2. 功能点目的

### 2.1 计划功能矩阵

| 功能点 | 目的 | 优先级 | 状态 |
|--------|------|--------|------|
| `AppConfig::load()` | 统一配置加载入口 | P0 | 未实现 |
| 环境变量解析 | 12-factor app 兼容 | P0 | 未实现 |
| TOML/YAML 解析 | 配置文件支持 | P0 | 未实现 |
| 配置验证 | 启动时错误捕获 | P1 | 未实现 |
| 热重载 | 运行时配置更新 | P2 | 未实现 |
| Profile 切换 | 多环境支持 | P1 | 未实现 |
| Secret 脱敏 | 安全日志输出 | P1 | 未实现 |

### 2.2 预期配置结构

根据 README 规划，配置分层结构如下：

```toml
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

---

## 3. 具体技术实现

### 3.1 当前实现

**文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-config/src/lib.rs`

```rust
//! WiFi-DensePose configuration (stub)
```

- 代码行数: 1
- 导出项: 0
- 依赖项: 0 (Cargo.toml 中 `[dependencies]` 为空)

### 3.2 Cargo.toml 配置

```toml
[package]
name = "wifi-densepose-config"
version.workspace = true      # 继承: 0.3.0
edition.workspace = true      # 继承: 2021
description = "Configuration management for WiFi-DensePose"
license.workspace = true
authors = ["rUv <ruv@ruv.net>", "WiFi-DensePose Contributors"]
repository.workspace = true
documentation.workspace = true
keywords = ["wifi", "configuration", "densepose", "settings", "toml"]
categories = ["config", "science"]
readme = "README.md"

[dependencies]
# 空 - 未声明任何依赖
```

### 3.3 计划技术栈

根据 workspace `Cargo.toml` 中的依赖规划：

| 依赖 | 版本 | 用途 |
|------|------|------|
| `config` | 0.14 | 分层配置管理 |
| `dotenvy` | 0.15 | .env 文件加载 |
| `envy` | 0.4 | 环境变量到 struct 映射 |
| `serde` | 1.0 | 配置序列化/反序列化 |
| `thiserror` | 1.0 | 错误类型定义 |

### 3.4 相关 crates 配置实现参考

由于本 crate 为 stub，以下分析相关 crates 中已实现的配置模式，作为未来实现的参考：

#### 3.4.1 wifi-densepose-core 中的配置类型

**文件**: `crates/wifi-densepose-core/src/traits.rs`

```rust
/// Configuration for signal processing.
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Deserialize, serde::Serialize))]
pub struct SignalProcessorConfig {
    pub buffer_size: usize,
    pub sample_rate_hz: f64,
    pub apply_noise_filter: bool,
    pub filter_cutoff_hz: f64,
    pub normalize_amplitude: bool,
    pub unwrap_phase: bool,
    pub window_function: WindowFunction,
}

/// Configuration for neural network inference.
#[derive(Debug, Clone)]
#[cfg_attr(feature = "serde", derive(serde::Deserialize, serde::Serialize))]
pub struct InferenceConfig {
    pub model_path: String,
    pub device: InferenceDevice,
    pub max_batch_size: usize,
    pub num_threads: usize,
    pub confidence_threshold: f32,
    pub nms_threshold: f32,
    pub use_fp16: bool,
}
```

#### 3.4.2 wifi-densepose-signal 中的配置实现

**文件**: `crates/wifi-densepose-signal/src/csi_processor.rs`

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CsiProcessorConfig {
    pub sampling_rate: f64,
    pub window_size: usize,
    pub overlap: f64,
    pub noise_threshold: f64,
    pub human_detection_threshold: f64,
    pub smoothing_factor: f64,
    pub max_history_size: usize,
    pub enable_preprocessing: bool,
    pub enable_feature_extraction: bool,
    pub enable_human_detection: bool,
}

impl Default for CsiProcessorConfig {
    fn default() -> Self {
        Self {
            sampling_rate: 1000.0,
            window_size: 256,
            overlap: 0.5,
            noise_threshold: -30.0,
            human_detection_threshold: 0.8,
            smoothing_factor: 0.9,
            max_history_size: 500,
            enable_preprocessing: true,
            enable_feature_extraction: true,
            enable_human_detection: true,
        }
    }
}

impl CsiProcessorConfig {
    pub fn validate(&self) -> Result<(), CsiProcessorError> {
        if self.sampling_rate <= 0.0 {
            return Err(CsiProcessorError::InvalidConfig(
                "sampling_rate must be positive".into(),
            ));
        }
        // ... 更多验证
        Ok(())
    }
}
```

#### 3.4.3 wifi-densepose-nn 中的配置实现

**文件**: `crates/wifi-densepose-nn/src/inference.rs`

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct InferenceOptions {
    #[serde(default = "default_batch_size")]
    pub batch_size: usize,
    #[serde(default)]
    pub use_gpu: bool,
    #[serde(default)]
    pub gpu_device_id: usize,
    #[serde(default = "default_num_threads")]
    pub num_threads: usize,
    #[serde(default = "default_optimize")]
    pub optimize: bool,
    #[serde(default)]
    pub memory_limit: usize,
    #[serde(default)]
    pub profiling: bool,
}

impl Default for InferenceOptions {
    fn default() -> Self {
        Self {
            batch_size: 1,
            use_gpu: false,
            gpu_device_id: 0,
            num_threads: 4,
            optimize: true,
            memory_limit: 0,
            profiling: false,
        }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 本 crate 文件结构

```
crates/wifi-densepose-config/
├── Cargo.toml          # 包配置 (14 行)
├── README.md           # 文档 (89 行)
└── src/
    └── lib.rs          # 唯一源码文件 (1 行 stub)
```

### 4.2 依赖方代码路径

当前 **无 crates 直接依赖** `wifi-densepose-config`。通过 `grep` 验证：

```bash
$ grep -r "wifi-densepose-config\|wifi_densepose_config" crates/ --include="*.toml" --include="*.rs"
# 无结果 (除本 crate 自身外)
```

### 4.3 相关配置实现参考路径

| 功能 | 参考文件路径 |
|------|-------------|
| SignalProcessorConfig | `crates/wifi-densepose-core/src/traits.rs:24-56` |
| InferenceConfig | `crates/wifi-densepose-core/src/traits.rs:145-177` |
| CsiProcessorConfig | `crates/wifi-densepose-signal/src/csi_processor.rs:224-382` |
| InferenceOptions | `crates/wifi-densepose-nn/src/inference.rs:17-94` |
| DensePoseConfig | `crates/wifi-densepose-nn/src/densepose.rs` (需进一步查看) |

### 4.4 Workspace 配置依赖

**文件**: `rust-port/wifi-densepose-rs/Cargo.toml`

```toml
[workspace.dependencies]
# Configuration
config = "0.14"
dotenvy = "0.15"
envy = "0.4"

# Internal crates
wifi-densepose-config = { version = "0.3.0", path = "crates/wifi-densepose-config" }
```

---

## 5. 依赖与外部交互

### 5.1 当前依赖状态

**无运行时依赖** - `Cargo.toml` 中 `[dependencies]` 段为空。

### 5.2 计划依赖分析

根据 workspace 配置和 README 规划，未来可能引入：

| 依赖 | 版本 | 用途 | 当前 workspace 是否已声明 |
|------|------|------|------------------------|
| config | 0.14 | 分层配置管理 | ✅ 已声明 |
| dotenvy | 0.15 | .env 文件加载 | ✅ 已声明 |
| envy | 0.4 | 环境变量映射 | ✅ 已声明 |
| serde | 1.0 | 序列化 | ✅ 已声明 |
| thiserror | 1.0 | 错误处理 | ✅ 已声明 |
| tracing | 0.1 | 日志/监控 | ✅ 已声明 |
| notify | ? | 文件热重载 | ❌ 需新增 |

### 5.3 消费者分析

当前无消费者。预期消费者（根据 ADR-001）：

| Consumer Crate | 预期使用场景 |
|----------------|-------------|
| wifi-densepose-api | 服务器绑定地址、WebSocket 路径 |
| wifi-densepose-cli | CLI 参数与配置文件合并 |
| wifi-densepose-sensing-server | 扫描参数、阈值配置 |
| wifi-densepose-desktop | Tauri 应用配置 |

### 5.4 与 core crate 的关系

预期将聚合以下 core 中的配置类型：

- `SignalProcessorConfig` (from `wifi_densepose_core::traits`)
- `InferenceConfig` (from `wifi_densepose_core::traits`)
- `QueryOptions` (from `wifi_densepose_core::traits`)

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险项 | 严重程度 | 描述 |
|--------|---------|------|
| 功能缺失 | 🔴 High | 完全 stub 状态，阻塞依赖它的功能开发 |
| 配置分散 | 🟡 Medium | 各 crate 自行定义配置，缺乏统一入口 |
| 重复实现 | 🟡 Medium | 消费者可能各自实现配置加载逻辑 |
| 版本漂移 | 🟢 Low | 与其他 crate 版本同步，但无实际代码依赖 |

### 6.2 边界条件

1. **配置优先级顺序** (需明确定义):
   ```
   默认值 < 配置文件 < 环境变量 < CLI 参数
   ```

2. **验证时机**:
   - 启动时验证 (fail-fast)
   - 运行时验证 (热重载场景)

3. **错误处理边界**:
   - 配置缺失: 使用默认值还是报错?
   - 配置格式错误: 提供详细的错误位置和修复建议

### 6.3 改进建议

#### 建议 1: 最小可用实现 (MVP)

```rust
// 建议的 lib.rs 初始实现
use serde::{Deserialize, Serialize};
use std::path::PathBuf;

#[derive(Debug, Clone, Deserialize, Serialize)]
pub struct AppConfig {
    pub server: ServerConfig,
    pub signal: SignalConfig,
    pub nn: NnConfig,
}

#[derive(Debug, Clone, Deserialize, Serialize)]
pub struct ServerConfig {
    #[serde(default = "default_bind_address")]
    pub bind_address: String,
}

fn default_bind_address() -> String {
    "0.0.0.0:3000".to_string()
}

// ... 其他配置子模块

impl AppConfig {
    pub fn load() -> anyhow::Result<Self> {
        // 基础实现: 从默认 + 环境变量加载
        let config = config::Config::builder()
            .add_source(config::Environment::with_prefix("WIFI_DENSEPOSE"))
            .build()?;
        
        Ok(config.try_deserialize()?)
    }
}
```

#### 建议 2: 配置分层架构

```
AppConfig (聚合根)
├── ServerConfig      # 来自 wifi-densepose-api 需求
├── SignalConfig      # 来自 wifi-densepose-signal 需求  
├── NnConfig          # 来自 wifi-densepose-nn 需求
├── HardwareConfig    # 来自 wifi-densepose-hardware 需求
└── DatabaseConfig    # 来自 wifi-densepose-db 需求
```

#### 建议 3: 与现有配置类型的集成

避免重复定义，通过 re-export 或 wrapper 模式复用：

```rust
// 复用 core 中的配置类型
pub use wifi_densepose_core::traits::SignalProcessorConfig;

// 提供配置加载扩展 trait
pub trait ConfigLoadable: Sized {
    fn from_config(config: &AppConfig) -> Self;
}
```

#### 建议 4: 渐进式实现路线图

| Phase | 目标 | 交付物 |
|-------|------|--------|
| 0.3.1 | 基础结构 | `AppConfig::load()` + 环境变量支持 |
| 0.3.2 | 文件配置 | TOML/YAML 配置文件支持 |
| 0.3.3 | 验证 | 配置 schema 验证 |
| 0.4.0 | 热重载 | 文件监听 + 配置更新通知 |

### 6.4 测试策略建议

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_default_config() {
        let config = AppConfig::default();
        assert_eq!(config.server.bind_address, "0.0.0.0:3000");
    }
    
    #[test]
    fn test_env_override() {
        std::env::set_var("WIFI_DENSEPOSE_SERVER_BIND_ADDRESS", "127.0.0.1:8080");
        let config = AppConfig::load().unwrap();
        assert_eq!(config.server.bind_address, "127.0.0.1:8080");
    }
    
    #[test]
    fn test_config_validation() {
        let invalid = SignalConfig {
            sample_rate: -1.0, // 无效值
        };
        assert!(invalid.validate().is_err());
    }
}
```

---

## 7. 总结

`wifi-densepose-config` 目前是一个**架构占位符 crate**，其存在意义在于：

1. **Workspace 结构完整性** - 符合 ADR-001 定义的 9-crate 架构
2. **配置管理职责预留** - 为未来集中式配置管理预留位置
3. **依赖关系占位** - 消费者 crate 可提前声明对其的依赖

**关键发现**:
- 代码实现度: **0%** (仅 1 行文档注释)
- 依赖关系: **孤立** (无消费者、无被依赖)
- 配置分散: 各功能 crate 自行定义配置类型 (如 `CsiProcessorConfig`、`InferenceOptions`)

**优先级建议**: 
- 短期: 实现 MVP 版本，提供基础的 `AppConfig::load()` 功能
- 中期: 整合分散在各 crate 的配置类型
- 长期: 实现热重载、secret 脱敏等高级功能
