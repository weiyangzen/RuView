# 研究文档: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/port/mod.rs`

## 场景与职责

本文件是 **BSSID Acquisition** 有界上下文（Bounded Context）的端口模块入口，遵循六边形架构（Hexagonal Architecture）设计原则。它定义了 WiFi 扫描后端抽象的统一接口，使得不同平台、不同层级的扫描实现可以透明地互换。

在 WiFi DensePose 系统中，该端口层承担以下核心职责：
1. **抽象平台差异**: 屏蔽 Windows (netsh/wlanapi)、macOS (CoreWLAN)、Linux (iw) 等平台的具体实现细节
2. **支持多层架构**: 允许 Tier 1 (子进程方式) 和 Tier 2 (原生 FFI) 扫描后端无缝切换
3. **便于测试**: 通过 trait 抽象，支持使用测试替身（test doubles）进行单元测试

## 功能点目的

### 1. 模块组织与导出

```rust
mod scan_port;
pub use scan_port::WlanScanPort;
```

- **目的**: 将 `scan_port.rs` 中定义的 `WlanScanPort` trait 作为本模块的唯一公共接口导出
- **设计意图**: 保持端口层的简洁性，调用方只需关注 `WlanScanPort` trait 而无需了解具体实现

## 具体技术实现

### 架构设计

该模块采用 **六边形架构（Ports and Adapters Pattern）**:

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Core                         │
│              (Pipeline, Registry, Domain)                   │
└──────────────────────┬──────────────────────────────────────┘
                       │ depends on
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  Port Layer (this module)                                   │
│  trait WlanScanPort {                                       │
│      fn scan(&self) -> Result<Vec<BssidObservation>, _>;    │
│      fn connected(&self) -> Result<Option<_>, _>;           │
│  }                                                          │
└──────────────────────┬──────────────────────────────────────┘
                       │ implemented by
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
   ┌──────────┐  ┌──────────┐  ┌──────────┐
   │ Netsh    │  │ WlanApi  │  │ LinuxIw  │
   │Scanner   │  │Scanner   │  │Scanner   │
   │(Tier 1)  │  │(Tier 2)  │  │(Linux)   │
   └──────────┘  └──────────┘  └──────────┘
```

### 关键类型与接口

| 类型/接口 | 定义位置 | 说明 |
|-----------|----------|------|
| `WlanScanPort` | `scan_port.rs` | 核心 trait，定义扫描和连接状态查询接口 |
| `BssidObservation` | `domain/bssid.rs` | 扫描结果数据结构，包含 BSSID、RSSI、信道等信息 |
| `WifiScanError` | `error.rs` | 统一错误类型，涵盖 MAC 解析、扫描失败、进程错误等 |

## 关键代码路径与文件引用

### 直接依赖

```
port/mod.rs
└── scan_port.rs (WlanScanPort trait 定义)
    ├── domain/bssid.rs (BssidObservation)
    └── error.rs (WifiScanError)
```

### 实现方（Implementors）

| 实现类型 | 文件路径 | 说明 |
|----------|----------|------|
| `NetshBssidScanner` | `adapter/netsh_scanner.rs` | Windows Tier 1，通过 netsh 子进程扫描 |
| `WlanApiScanner` | `adapter/wlanapi_scanner.rs` | Windows Tier 2，带指标统计的包装器 |
| `LinuxIwScanner` | `adapter/linux_scanner.rs` | Linux 平台，解析 iw 输出 |
| `MacosCoreWlanScanner` | `adapter/macos_scanner.rs` | macOS 平台，CoreWLAN 适配器 |

### 调用方（Callers）

```
lib.rs (crate root)
├── re-exports WlanScanPort
└── used by pipeline/orchestrator.rs (WindowsWifiPipeline)

adapter/mod.rs
├── uses WlanScanPort for documentation
└── adapter implementations implement this trait
```

## 依赖与外部交互

### 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `domain::bssid::BssidObservation` | trait 方法返回的核心数据类型 |
| `error::WifiScanError` | 统一的错误处理类型 |

### 外部系统交互

该模块本身不直接与外部系统交互，但通过 trait 抽象了以下外部能力：

1. **Windows WLAN Service**: 通过 netsh.exe 或 wlanapi.dll 调用
2. **Linux Wireless Tools**: 通过 iw 命令获取扫描结果
3. **macOS CoreWLAN**: 通过 Swift helper 二进制调用 CoreWLAN 框架

## 风险、边界与改进建议

### 当前风险

1. **trait 方法同步性限制**: 
   - `WlanScanPort` 目前只定义了同步接口
   - `NetshBssidScanner` 故意不实现此 trait（文档说明），因为它需要同步接口
   - `WlanApiScanner` 实现了 trait 但内部仍是同步调用

2. **connected() 方法实现不完整**:
   - `WlanApiScanner.connected()` 使用启发式方法（返回信号最强的 BSSID）
   - 并非真正查询当前连接状态，可能导致误判

3. **平台适配器编译条件**:
   - macOS 和 Linux 适配器使用 `#[cfg(target_os = ...)]` 条件编译
   - 跨平台代码需要在适配器模块中处理，端口层无法强制统一行为

### 边界情况

1. **空扫描结果**: trait 允许返回空 Vec，调用方需处理
2. **权限问题**: Windows 上扫描需要管理员权限，错误通过 `WifiScanError::ProcessError` 传递
3. **并发安全**: `WlanScanPort: Send + Sync` 约束确保实现可跨线程使用

### 改进建议

1. **添加异步接口**:
   ```rust
   // 建议添加 async trait 或返回 Future 的方法
   async fn scan_async(&self) -> Result<Vec<BssidObservation>, WifiScanError>;
   ```

2. **connected() 方法改进**:
   - 在 Windows 上可通过 `WlanQueryInterface` 真正查询连接状态
   - 区分 "未连接" 和 "无法确定连接状态"

3. **添加扫描能力查询**:
   ```rust
   fn capabilities(&self) -> ScanCapabilities;
   
   struct ScanCapabilities {
       max_scan_rate_hz: f64,
       supports_connected_query: bool,
       supports_background_scan: bool,
   }
   ```

4. **文档完善**:
   - 添加 trait 使用示例代码
   - 明确各平台适配器的 feature gate 要求

### 相关 ADR

- **ADR-022**: BSSID Acquisition 有界上下文设计
- **ADR-025**: macOS CoreWLAN 适配器设计（如适用）
