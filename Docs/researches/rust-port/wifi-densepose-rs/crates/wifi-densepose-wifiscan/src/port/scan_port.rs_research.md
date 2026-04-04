# 研究文档: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/port/scan_port.rs`

## 场景与职责

本文件定义了 WiFi DensePose 系统中 **BSSID 扫描的核心抽象接口** —— `WlanScanPort` trait。这是六边形架构中的**驱动侧端口（Driving Side Port）**，为应用核心提供统一的 WiFi 扫描能力，同时屏蔽底层平台实现的差异。

### 核心职责

1. **抽象平台扫描后端**: 无论是 Windows 的 netsh、wlanapi，还是 Linux 的 iw，还是 macOS 的 CoreWLAN，都通过统一接口暴露
2. **支持多层级实现**: 
   - Tier 1: 子进程方式（netsh），扫描频率约 2Hz
   - Tier 2: 原生 FFI（wlanapi），目标扫描频率 10-20Hz
3. **保证线程安全**: 通过 `Send + Sync` 约束确保实现可在多线程环境中安全使用

## 功能点目的

### `WlanScanPort` Trait

```rust
pub trait WlanScanPort: Send + Sync {
    /// Perform a scan and return all currently visible BSSIDs.
    fn scan(&self) -> Result<Vec<BssidObservation>, WifiScanError>;

    /// Return the BSSID to which the adapter is currently connected, if any.
    fn connected(&self) -> Result<Option<BssidObservation>, WifiScanError>;
}
```

#### 方法详解

| 方法 | 返回类型 | 目的 |
|------|----------|------|
| `scan()` | `Result<Vec<BssidObservation>, WifiScanError>` | 执行一次 WiFi 扫描，返回所有可见的 BSSID 观测数据 |
| `connected()` | `Result<Option<BssidObservation>, WifiScanError>` | 返回当前连接的 BSSID（如果有），用于确定参考点或主信号源 |

### 约束设计

```rust
pub trait WlanScanPort: Send + Sync
```

- **`Send`**: 允许实现跨线程转移所有权
- **`Sync`**: 允许实现被多个线程同时引用
- **设计意图**: 扫描器通常需要在后台线程执行，这些约束确保线程安全

## 具体技术实现

### 数据流架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Caller (Pipeline/Orchestrator)              │
│                                                                     │
│  let scanner = WlanApiScanner::new();                               │
│  let observations = scanner.scan()?;  ◄─────────────────────────┐   │
│  let connected = scanner.connected()?;                          │   │
└─────────────────────────────────────────────────────────────────┼───┘
                                                                  │
                              implements WlanScanPort             │
                                                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  WlanApiScanner (adapter/wlanapi_scanner.rs)                        │
│  ─────────────────────────────────────────                          │
│  impl WlanScanPort for WlanApiScanner {                             │
│      fn scan(&self) -> Result<Vec<BssidObservation>, _> {           │
│          self.scan_instrumented()  // 带指标统计                     │
│      }                                                              │
│      fn connected(&self) -> Result<Option<_>, _> {                  │
│          // 扫描后返回信号最强的 BSSID（启发式）                      │
│      }                                                              │
│  }                                                                  │
└─────────────────────────────────────────────────────────────────────┘
                              delegates to
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│  NetshBssidScanner (adapter/netsh_scanner.rs)                       │
│  ────────────────────────────────────────────                       │
│  scan_sync() -> spawns "netsh wlan show networks mode=bssid"        │
│              -> parses text output                                  │
│              -> returns Vec<BssidObservation>                       │
└─────────────────────────────────────────────────────────────────────┘
```

### 核心数据类型

#### `BssidObservation` (domain/bssid.rs)

扫描结果的基本单元，包含以下字段：

```rust
pub struct BssidObservation {
    pub bssid: BssidId,          // 6字节 MAC 地址
    pub rssi_dbm: f64,           // 信号强度 (dBm)，典型值 -30 到 -90
    pub signal_pct: f64,         // 信号质量百分比 (0-100)
    pub channel: u8,             // 802.11 信道号
    pub band: BandType,          // 频段 (2.4GHz/5GHz/6GHz)
    pub radio_type: RadioType,   // 无线标准 (802.11n/ac/ax/be)
    pub ssid: String,            // 网络名称（可能为空）
    pub timestamp: Instant,      // 观测时间戳
}
```

#### `WifiScanError` (error.rs)

统一的错误类型：

```rust
pub enum WifiScanError {
    InvalidMac { len: usize },           // MAC 地址长度错误
    MacParseFailed { input: String },    // MAC 字符串解析失败
    ScanFailed { reason: String },       // 扫描操作失败
    InsufficientBssids { observed: usize, required: usize },
    BssidNotFound { bssid: [u8; 6] },
    SubcarrierMapFull { max: usize },
    RssiOutOfRange { value: f64 },
    Unsupported(String),
    ProcessError(String),                // 子进程执行错误
    ParseError(String),                  // 输出解析错误
}
```

### 信号转换算法

#### 百分比到 dBm 转换

```rust
// BssidObservation::pct_to_dbm(pct: f64) -> f64
// 公式: dBm = (pct / 2) - 100
// 映射关系:
//   100% -> -50 dBm (最强信号)
//   0%   -> -100 dBm (最弱信号/无信号)
```

此转换与 Windows WLAN API 使用的线性映射一致。

#### RSSI 到幅度转换

```rust
// BssidObservation::rssi_to_amplitude(rssi_dbm: f64) -> f64
// 公式: 10^((rssi_dbm + 100) / 20)
// 映射关系:
//   -100 dBm -> 1.0
//   -80 dBm  -> 10.0
//   -60 dBm  -> 100.0
```

用于生成伪 CSI 帧（pseudo-CSI frames）供 DensePose 管道使用。

## 关键代码路径与文件引用

### 实现者（Implementors）

| 实现类型 | 文件 | 实现特点 |
|----------|------|----------|
| `WlanApiScanner` | `adapter/wlanapi_scanner.rs` | 当前包装 `NetshBssidScanner`，添加指标统计；未来计划使用原生 wlanapi.dll FFI |

**关键实现代码** (`adapter/wlanapi_scanner.rs:234-254`):
```rust
impl WlanScanPort for WlanApiScanner {
    fn scan(&self) -> Result<Vec<BssidObservation>, WifiScanError> {
        self.scan_instrumented()  // 带性能指标收集
    }

    fn connected(&self) -> Result<Option<BssidObservation>, WifiScanError> {
        // 当前实现：扫描后返回信号最强的 BSSID
        let mut results = self.scan_instrumented()?;
        results.sort_by(|a, b| b.rssi_dbm.partial_cmp(&a.rssi_dbm).unwrap_or(Equal));
        Ok(Some(results.swap_remove(0)))
    }
}
```

### 调用方（Callers）

1. **Pipeline Orchestrator** (`pipeline/orchestrator.rs`):
   - `WindowsWifiPipeline` 使用 `WlanScanPort` 进行周期性扫描
   - 扫描结果输入到 `BssidRegistry` 进行跟踪和聚合

2. **直接用户代码** (通过 `lib.rs` re-export):
   ```rust
   use wifi_densepose_wifiscan::{WlanScanPort, WlanApiScanner};
   
   let scanner = WlanApiScanner::new();
   let observations = scanner.scan()?;
   ```

### 相关模块依赖图

```
port/scan_port.rs
├── uses domain::bssid::BssidObservation
│   └── domain/bssid.rs (BssidId, BandType, RadioType)
├── uses error::WifiScanError
│   └── error.rs
└── implemented by adapter/wlanapi_scanner.rs
    ├── uses adapter::netsh_scanner::NetshBssidScanner
    │   └── executes "netsh wlan show networks mode=bssid"
    └── records ScanMetrics (scan_count, total_bssids, estimated_rate_hz)
```

## 依赖与外部交互

### 编译时依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `BssidObservation` | `crate::domain::bssid` | trait 方法返回类型 |
| `WifiScanError` | `crate::error` | 统一错误处理 |

### 运行时外部交互

通过实现者（如 `WlanApiScanner`）间接与以下外部系统交互：

1. **Windows 系统**:
   - `netsh.exe wlan show networks mode=bssid` (Tier 1)
   - 未来: `wlanapi.dll` (Tier 2) 通过 FFI 调用:
     - `WlanOpenHandle`
     - `WlanEnumInterfaces`
     - `WlanScan`
     - `WlanGetNetworkBssList`

2. **权限要求**:
   - Windows: 需要管理员权限执行 netsh 扫描
   - 错误通过 `WifiScanError::ProcessError` 传递

## 风险、边界与改进建议

### 当前风险

#### 1. `connected()` 方法实现不完整

**问题**: 当前 `WlanApiScanner.connected()` 实现使用启发式方法（返回信号最强的 BSSID），而非真正查询当前连接状态。

**代码** (`adapter/wlanapi_scanner.rs:239-253`):
```rust
fn connected(&self) -> Result<Option<BssidObservation>, WifiScanError> {
    // Not yet implemented for Tier 2 -- fall back to a full scan and
    // return the strongest signal (heuristic for "likely connected").
    let mut results = self.scan_instrumented()?;
    if results.is_empty() {
        return Ok(None);
    }
    results.sort_by(|a, b| { /* sort by rssi_dbm descending */ });
    Ok(Some(results.swap_remove(0)))
}
```

**影响**: 
- 可能返回未实际连接的 BSSID（如果附近有更弱的已连接网络和更强的未连接网络）
- 无法区分 "未连接任何网络" 和 "扫描失败"

#### 2. Trait 异步性限制

**问题**: `WlanScanPort` 只定义了同步接口，但底层扫描操作（尤其是子进程方式）是阻塞的。

**当前 workaround**:
- `WlanApiScanner` 提供 `scan_async()` 方法（feature-gated behind `"wlanapi"`）
- 使用 `tokio::task::spawn_blocking` 包装同步调用

**代码** (`adapter/wlanapi_scanner.rs:191-221`):
```rust
#[cfg(feature = "wlanapi")]
pub async fn scan_async(&self) -> Result<Vec<BssidObservation>, WifiScanError> {
    let inner = NetshBssidScanner::new();
    let results = tokio::task::spawn_blocking(move || inner.scan_sync())
        .await
        .map_err(|e| WifiScanError::ScanFailed { reason: format!("...") })??;
    // ... metrics recording
}
```

**问题**: `scan_async` 不是 trait 方法，无法通过 trait object 调用。

#### 3. 扫描频率限制

**Tier 1 (netsh)**:
- 实际扫描频率受限于子进程开销和 Windows WLAN 服务缓存
- 典型频率约 2Hz，难以满足实时感知需求

**Tier 2 (计划)**:
- 目标 10-20Hz，但原生 FFI 实现尚未完成
- 当前 `WlanApiScanner` 仍是 Tier 1 的包装器

### 边界情况

| 场景 | 行为 | 处理位置 |
|------|------|----------|
| 无 WiFi 适配器 | `ProcessError` 或空结果 | `netsh_scanner.rs` |
| 无可见网络 | 返回空 `Vec` | `netsh_scanner.rs` |
| 权限不足 | `ProcessError` | `netsh_scanner.rs` |
| 隐藏 SSID | SSID 字段为空字符串 | `netsh_scanner.rs` |
| 并发扫描 | 依赖 `Sync` 约束，但底层实现可能串行化 | 各 adapter |

### 改进建议

#### 1. 完善 `connected()` 实现

```rust
// 建议: 使用 Windows WLAN API 真正查询连接状态
fn connected(&self) -> Result<Option<BssidObservation>, WifiScanError> {
    // 调用 WlanQueryInterface 获取当前连接信息
    // 而非依赖信号强度启发式
}
```

#### 2. 添加异步 trait 支持

```rust
// 方案 A: 使用 async-trait crate
#[async_trait]
pub trait WlanScanPortAsync: Send + Sync {
    async fn scan(&self) -> Result<Vec<BssidObservation>, WifiScanError>;
    async fn connected(&self) -> Result<Option<BssidObservation>, WifiScanError>;
}

// 方案 B: 返回 Future (Rust 1.75+ 原生 async trait)
pub trait WlanScanPort: Send + Sync {
    fn scan(&self) -> impl Future<Output = Result<Vec<BssidObservation>, WifiScanError>> + Send;
}
```

#### 3. 添加扫描能力查询

```rust
pub struct ScanCapabilities {
    pub max_scan_rate_hz: f64,
    pub supports_connected_query: bool,
    pub supports_background_scan: bool,
    pub supports_async_scan: bool,
}

pub trait WlanScanPort: Send + Sync {
    fn capabilities(&self) -> ScanCapabilities;
    // ... existing methods
}
```

#### 4. 优化 Tier 2 实现

完成 `wlanapi_scanner.rs` 中注释的 FFI 实现：

```rust
// 当前为占位符 (wlan_ffi mod, lines 304-340)
mod wlan_ffi {
    pub const WLAN_CLIENT_VERSION_2: u32 = 2;
    pub const DOT11_BSS_TYPE_INFRASTRUCTURE: u32 = 1;
    
    // TODO: 添加 extern "system" FFI 声明
    // fn WlanOpenHandle(...) -> u32;
    // fn WlanEnumInterfaces(...) -> u32;
    // fn WlanScan(...) -> u32;
    // fn WlanGetNetworkBssList(...) -> u32;
    // fn WlanCloseHandle(...) -> u32;
}
```

### 相关 ADR 与文档

- **ADR-022**: BSSID Acquisition 有界上下文设计
- **Tier 1 vs Tier 2**: 文档明确区分了两层架构的目标和限制
- **Future Work**: `wlanapi_scanner.rs` 中包含详细的原生 FFI 实现计划

### 测试覆盖

测试主要集中在实现者（如 `WlanApiScanner`）而非 trait 本身：

- `adapter/wlanapi_scanner.rs` 测试 (`tests` mod, lines 346-474):
  - 构造测试
  - 频率转换测试
  - Trait 合规性测试 (`implements_wlan_scan_port`)
  - 指标统计测试
  - 速率估算测试

- `adapter/netsh_scanner.rs` 测试:
  - 输出解析测试（覆盖多种边缘情况）
  - 信号转换测试
  - 多 SSID/BSSID 场景测试
