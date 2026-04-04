# lib.rs 深度研究文档

## 场景与职责

`lib.rs` 是 `wifi-densepose-wifiscan` crate 的库入口文件，承担以下核心职责：

1. **模块组织**: 声明并导出 crate 的所有公共模块（adapter、domain、error、pipeline、port）
2. **API 聚合**: 通过 `pub use` 将关键类型提升到 crate 根命名空间，简化下游使用
3. **平台适配**: 使用条件编译 (`#[cfg]`) 实现跨平台 API 暴露（Windows、macOS、Linux）
4. **功能门控**: 通过 feature flags 控制可选功能的编译（serde、pipeline、wlanapi）

该 crate 在 WiFi DensePose 系统架构中实现 **ADR-022**（多 BSSID WiFi 扫描与增强感知），是 BSSID Acquisition 有界上下文的领域层实现。

## 功能点目的

### 1. 模块声明与文档

```rust
pub mod adapter;   // 平台特定的扫描适配器实现
pub mod domain;    // 领域类型（BSSID、帧、注册表）
pub mod error;     // 错误类型定义
pub mod pipeline;  // 信号智能管道（feature = "pipeline"）
pub mod port;      // 端口抽象（六边形架构）
```

每个模块都对应 ADR-022 中定义的架构组件：
- **domain**: 共享内核（Shared Kernel）中的值对象和实体
- **port**: 六边形架构的驱动端口（Driving Ports）
- **adapter**: 端口的具体适配器实现（Tier 1/Tier 2）
- **pipeline**: Phase 2 信号智能管道（可选功能）

### 2. 平台条件导出

```rust
// Windows（全平台）
pub use adapter::NetshBssidScanner;
pub use adapter::parse_netsh_output;
pub use adapter::WlanApiScanner;

// macOS 专用
#[cfg(target_os = "macos")]
pub use adapter::MacosCoreWlanScanner;
#[cfg(target_os = "macos")]
pub use adapter::parse_macos_scan_output;

// Linux 专用
#[cfg(target_os = "linux")]
pub use adapter::LinuxIwScanner;
#[cfg(target_os = "linux")]
pub use adapter::parse_iw_scan_output;
```

这种设计允许下游代码编写跨平台逻辑，同时只在目标平台编译相关实现。

### 3. 核心类型统一导出

将领域层的关键类型统一暴露，使下游可以通过单一导入使用：

```rust
pub use domain::bssid::{BandType, BssidId, BssidObservation, RadioType};
pub use domain::frame::MultiApFrame;
pub use domain::registry::{BssidEntry, BssidMeta, BssidRegistry, RunningStats};
pub use domain::result::EnhancedSensingResult;
pub use error::WifiScanError;
pub use port::WlanScanPort;
```

### 4. 功能门控管道

```rust
#[cfg(feature = "pipeline")]
pub use pipeline::WindowsWifiPipeline;
```

`pipeline` 模块包含 8 个子模块（predictive_gate、attention_weighter、correlator 等），通过 feature flag 控制编译，允许下游在不需信号处理时减少依赖。

## 具体技术实现

### 条件编译策略

| 条件 | 适用平台 | 导出的适配器 |
|-----|---------|-------------|
| 无条件 | 所有平台 | `NetshBssidScanner`, `WlanApiScanner` |
| `#[cfg(target_os = "macos")]` | macOS | `MacosCoreWlanScanner` |
| `#[cfg(target_os = "linux")]` | Linux | `LinuxIwScanner` |
| `#[cfg(feature = "pipeline")]` | 启用 pipeline feature | `WindowsWifiPipeline` |

**技术细节**: 使用 `target_os` 而非 `target_family` 进行精确平台匹配，因为适配器实现与具体操作系统命令行工具绑定（`netsh`、`iw`、CoreWLAN）。

### 模块可见性设计

```rust
pub mod adapter;  // 公共，允许下游访问子模块
pub mod domain;   // 公共，允许下游访问子模块
pub mod error;    // 公共
pub mod pipeline; // 公共，但内容受 feature 控制
pub mod port;     // 公共
```

所有模块均为 `pub`，遵循 Rust 的"私有默认，显式公开"哲学。下游可以通过 `wifi_densepose_wifiscan::domain::bssid::BssidId` 或简化的 `wifi_densepose_wifiscan::BssidId` 访问类型。

### 文档注释规范

文件头部的 crate 级文档遵循 `rustdoc` 标准：

```rust
//! # wifi-densepose-wifiscan
//!
//! Domain layer for multi-BSSID WiFi scanning and enhanced sensing (ADR-022).
//!
//! This crate implements the **BSSID Acquisition** bounded context, providing:
//!
//! - **Domain types**: [`BssidId`], [`BssidObservation`], [`BandType`], [`RadioType`]
//! - **Port**: [`WlanScanPort`] -- trait abstracting the platform scan backend
//! - **Adapters**:
//!   - [`NetshBssidScanner`] -- Windows, parses `netsh wlan show networks mode=bssid`
//!   - `MacosCoreWlanScanner` -- macOS, invokes CoreWLAN Swift helper (ADR-025)
//!   - `LinuxIwScanner` -- Linux, parses `iw dev <iface> scan` output
```

特点：
- 使用 `//!` 语法编写模块级文档
- 交叉引用使用 ``[`Type`]`` 语法，rustdoc 会自动生成链接
- 明确引用架构决策记录（ADR-022、ADR-025）

## 关键代码路径与文件引用

### 导出类型的定义位置

| 导出语句 | 定义位置 | 类型类别 |
|---------|---------|---------|
| `NetshBssidScanner` | `adapter/netsh_scanner.rs:37` | 结构体（Tier 1 适配器） |
| `parse_netsh_output` | `adapter/netsh_scanner.rs:144` | 函数（解析器） |
| `WlanApiScanner` | `adapter/wlanapi_scanner.rs:84` | 结构体（Tier 2 适配器） |
| `MacosCoreWlanScanner` | `adapter/macos_scanner.rs` | 结构体（macOS 适配器） |
| `LinuxIwScanner` | `adapter/linux_scanner.rs` | 结构体（Linux 适配器） |
| `BssidId` | `domain/bssid.rs:23` | 值对象（MAC 地址包装器） |
| `BssidObservation` | `domain/bssid.rs:171` | 结构体（单次观测） |
| `MultiApFrame` | `domain/frame.rs:19` | 结构体（多 AP 帧） |
| `BssidRegistry` | `domain/registry.rs:216` | 实体（聚合根） |
| `WlanScanPort` | `port/scan_port.rs:11` | Trait（端口抽象） |
| `WifiScanError` | `error.rs:7` | 枚举（错误类型） |

### 模块依赖关系

```
lib.rs
├── adapter/
│   ├── mod.rs          # 条件导出平台适配器
│   ├── netsh_scanner.rs    # Windows Tier 1
│   ├── wlanapi_scanner.rs  # Windows Tier 2
│   ├── macos_scanner.rs    # macOS (条件编译)
│   └── linux_scanner.rs    # Linux (条件编译)
├── domain/
│   ├── mod.rs          # 导出领域类型
│   ├── bssid.rs        # BssidId, BssidObservation, BandType, RadioType
│   ├── frame.rs        # MultiApFrame
│   ├── registry.rs     # BssidRegistry, BssidEntry, RunningStats
│   └── result.rs       # EnhancedSensingResult
├── error/
│   └── error.rs        # WifiScanError
├── pipeline/
│   └── mod.rs          # 条件编译信号处理管道
└── port/
    ├── mod.rs          # 导出端口 trait
    └── scan_port.rs    # WlanScanPort
```

## 依赖与外部交互

### Cargo.toml 配置

```toml
[features]
default = ["serde", "pipeline"]
serde = ["dep:serde"]
pipeline = []
wlanapi = ["dep:tokio"]
```

Feature 与模块的对应关系：
- `serde`: 为 `BandType`、`RadioType` 等类型添加序列化支持
- `pipeline`: 启用 `pipeline/` 目录下的所有模块
- `wlanapi`: 为 `WlanApiScanner` 添加 `scan_async()` 方法

### 跨 crate 依赖

| 依赖 | 用途 | 可选 |
|-----|------|-----|
| `tracing` | 日志记录（通过 workspace） | 否 |
| `serde` | 序列化支持 | 是（feature = "serde"） |
| `tokio` | 异步运行时（用于 scan_async） | 是（feature = "wlanapi"） |

### 下游使用者预期

典型的下游使用模式：

```rust
// 同步扫描（Tier 1）
use wifi_densepose_wifiscan::{NetshBssidScanner, WlanScanPort};

let scanner = NetshBssidScanner::new();
let observations = scanner.scan()?;
```

```rust
// 异步扫描（Tier 2，需启用 wlanapi feature）
use wifi_densepose_wifiscan::WlanApiScanner;

let scanner = WlanApiScanner::new();
let observations = scanner.scan_async().await?;
```

```rust
// 多 AP 帧构建
use wifi_densepose_wifiscan::BssidRegistry;

let mut registry = BssidRegistry::default();
registry.update(&observations);
let frame = registry.to_multi_ap_frame();
```

## 风险、边界与改进建议

### 当前风险

1. **平台适配器无条件导出**:
   - `NetshBssidScanner` 和 `WlanApiScanner` 在所有平台都导出，但只在 Windows 上有意义
   - 风险：非 Windows 用户可能误用，导致运行时错误而非编译时错误
   - 建议：添加 `#[cfg(target_os = "windows")]` 限制

2. **Pipeline 功能命名平台相关**:
   - `WindowsWifiPipeline` 被导出为 `pipeline::WindowsWifiPipeline`
   - 但 pipeline 模块本身跨平台可用（只是默认实现可能针对 Windows）
   - 建议：考虑重命名为 `WifiPipeline` 或添加平台抽象层

3. **缺少 re-export 完整性检查**:
   - 新增 domain 类型时容易忘记在 lib.rs 添加 `pub use`
   - 建议：添加 CI 检查确保所有 `pub` 类型都在 crate 根导出

### 边界条件

1. **空观测处理**: `BssidRegistry::update()` 接受空切片，但 `to_multi_ap_frame()` 会返回空帧
2. **平台检测时机**: 条件编译在编译期确定，运行时无法切换适配器
3. **Feature 冲突**: `pipeline` 和 `wlanapi` 可以独立启用，无互斥关系

### 改进建议

1. **添加平台检测编译错误**:
```rust
#[cfg(all(not(target_os = "windows"), not(target_os = "macos"), not(target_os = "linux")))]
compile_error!("wifi-densepose-wifiscan only supports Windows, macOS, and Linux");
```

2. **细化适配器平台限制**:
```rust
// 当前
pub use adapter::NetshBssidScanner;

// 建议
#[cfg(target_os = "windows")]
pub use adapter::NetshBssidScanner;
#[cfg(target_os = "windows")]
pub use adapter::WlanApiScanner;
```

3. **添加 crate 级 prelude 模块**:
```rust
pub mod prelude {
    pub use crate::{
        BssidId, BssidObservation, BssidRegistry, 
        WlanScanPort, WifiScanError
    };
}
```

4. **版本兼容性声明**:
   - 当前 crate 使用 `version.workspace = true`
   - 建议在文档中明确 API 稳定性承诺（如遵循 semver）

5. **添加集成测试示例**:
```rust
#[cfg(test)]
mod integration_tests {
    use super::*;
    
    #[test]
    fn test_end_to_end_scan_and_frame_build() {
        // 验证从扫描到帧构建的完整流程
    }
}
```

### 架构一致性检查

对照 ADR-022 检查实现一致性：

| ADR-022 要求 | lib.rs 实现状态 | 备注 |
|-------------|----------------|------|
| BSSID Acquisition 有界上下文 | ✅ | 模块组织清晰 |
| WlanScanPort 端口抽象 | ✅ | 在 port/scan_port.rs 定义 |
| Tier 1 (netsh) 适配器 | ✅ | NetshBssidScanner 导出 |
| Tier 2 (wlanapi) 适配器 | ✅ | WlanApiScanner 导出 |
| 多 AP 帧构造 | ✅ | MultiApFrame 导出 |
| 信号智能管道 | ✅ | pipeline 模块（feature-gated） |
| 跨平台支持 | ⚠️ | macOS/Linux 适配器待完善 |

macOS 和 Linux 适配器在 `adapter/macos_scanner.rs` 和 `adapter/linux_scanner.rs` 中声明，但当前代码库中这些文件可能为空或仅包含占位实现。
