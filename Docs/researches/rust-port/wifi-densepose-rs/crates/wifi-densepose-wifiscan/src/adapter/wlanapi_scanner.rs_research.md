# Windows WLAN API Scanner 研究文档

## 文件信息
- **源文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/adapter/wlanapi_scanner.rs`
- **文件大小**: 16,138 bytes
- **所属模块**: `wifi-densepose-wifiscan` crate - adapter 模块
- **平台限定**: Windows (Tier 2 扫描器)
- **关联 ADR**: ADR-022 (BSSID Acquisition)

---

## 1. 场景与职责

### 1.1 定位与目标
`WlanApiScanner` 是 WiFi DensePose Rust 移植项目中 Windows 平台的 **Tier 2 WiFi BSSID 扫描适配器**。它包装 Tier 1 的 `NetshBssidScanner`，提供：
1. 扫描性能指标收集
2. 异步扫描支持（feature-gated）
3. 统一的 `WlanScanPort` trait 实现
4. 未来原生 WLAN API FFI 的迁移路径

### 1.2 核心职责
1. **性能指标**: 收集扫描次数、BSSID 计数、扫描耗时
2. **速率估计**: 基于扫描间隔计算估计扫描频率 (Hz)
3. **异步支持**: 通过 `tokio::task::spawn_blocking` 提供 async 接口
4. **端口实现**: 实现 `WlanScanPort` trait，提供统一接口
5. **连接检测**: 提供已连接 BSSID 检测（启发式实现）

### 1.3 架构角色
在六边形架构中，本模块属于**适配器层(Adapter)**：
- **实现端口**: `WlanScanPort` trait（同步 + 异步）
- **包装 Tier 1**: 内部使用 `NetshBssidScanner`
- **依赖域层**: `BssidObservation`
- **依赖错误层**: `WifiScanError`

### 1.4 演进路径

```
当前状态 (Tier 2 Wrapper)
    │
    ├── 包装 NetshBssidScanner
    ├── 提供指标和 async 支持
    └── 目标: 10-20 Hz (实际 ~2 Hz，受限于 netsh)
    
未来状态 (Native FFI)
    │
    ├── 直接调用 wlanapi.dll
    ├── WlanOpenHandle / WlanEnumInterfaces
    ├── WlanScan / WlanGetNetworkBssList
    └── 目标: 10-20 Hz (真正实现)
```

---

## 2. 功能点目的

### 2.1 扫描指标

```rust
#[derive(Debug, Clone)]
pub struct ScanMetrics {
    pub scan_count: u64,              // 总扫描次数
    pub total_bssids_observed: u64,   // 累计观测 BSSID 数
    pub last_scan_duration: Option<Duration>,  // 上次扫描耗时
    pub estimated_rate_hz: Option<f64>,        // 估计扫描频率
}
```

**速率计算**:
```rust
estimated_rate_hz = 1.0 / last_scan_duration_secs
```

### 2.2 同步 vs 异步接口

| 方法 | 特性 | 适用场景 |
|------|------|----------|
| `scan()` | 同步，带指标 | 简单同步代码 |
| `scan_async()` | 异步，spawn_blocking | async runtime 环境 |

**异步实现**:
```rust
#[cfg(feature = "wlanapi")]
pub async fn scan_async(&self) -> Result<Vec<BssidObservation>, WifiScanError> {
    let inner = NetshBssidScanner::new();
    let results = tokio::task::spawn_blocking(move || inner.scan_sync())
        .await
        .map_err(|e| ... )??;
    // 记录指标...
    Ok(results)
}
```

### 2.3 WlanScanPort Trait 实现

```rust
impl WlanScanPort for WlanApiScanner {
    fn scan(&self) -> Result<Vec<BssidObservation>, WifiScanError> {
        self.scan_instrumented()
    }

    fn connected(&self) -> Result<Option<BssidObservation>, WifiScanError> {
        // 启发式: 返回信号最强的 BSSID
        let mut results = self.scan_instrumented()?;
        results.sort_by(|a, b| b.rssi_dbm.partial_cmp(&a.rssi_dbm).unwrap());
        Ok(results.into_iter().next())
    }
}
```

### 2.4 原生 WLAN API 占位

模块包含未实现的 FFI 常量和工具函数：

```rust
#[allow(dead_code)]
mod wlan_ffi {
    pub const WLAN_CLIENT_VERSION_2: u32 = 2;
    pub const DOT11_BSS_TYPE_INFRASTRUCTURE: u32 = 1;
    
    pub fn freq_khz_to_channel(frequency_khz: u32) -> u8 { ... }
    pub fn freq_khz_to_band(frequency_khz: u32) -> u8 { ... }
}
```

**未来 FFI 函数**（已文档化）：
- `WlanOpenHandle` - 打开 WLAN 服务会话
- `WlanEnumInterfaces` - 枚举 WLAN 接口
- `WlanScan` - 触发扫描
- `WlanGetNetworkBssList` - 获取 BSS 列表
- `WlanCloseHandle` - 关闭会话

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// Tier 2 WLAN API 扫描器
pub struct WlanApiScanner {
    inner: NetshBssidScanner,                    // Tier 1 包装
    scan_count: AtomicU64,                       // 扫描计数（原子）
    total_bssids: AtomicU64,                     // BSSID 计数（原子）
    last_scan_start: std::sync::Mutex<Option<Instant>>,  // 上次扫描开始时间
    last_scan_duration: std::sync::Mutex<Option<Duration>>, // 上次扫描耗时
}

/// 扫描指标
#[derive(Debug, Clone)]
pub struct ScanMetrics {
    pub scan_count: u64,
    pub total_bssids_observed: u64,
    pub last_scan_duration: Option<Duration>,
    pub estimated_rate_hz: Option<f64>,
}
```

**线程安全设计**:
- `AtomicU64`: 计数器使用宽松内存序（`Ordering::Relaxed`），性能优先
- `Mutex<Option<Instant>>`: 时间戳需要内部可变性，但锁持有时间极短

### 3.2 关键流程

#### 同步扫描流程 (`scan_instrumented`)
```
1. 记录扫描开始时间 (Instant::now())
   - 更新 last_scan_start

2. 调用 inner.scan_sync() (NetshBssidScanner)

3. 计算耗时
   - 更新 last_scan_duration

4. 更新指标
   - scan_count += 1
   - total_bssids += results.len()

5. 记录 tracing::debug! 日志

6. 返回结果
```

#### 异步扫描流程 (`scan_async`)
```
1. 创建新的 NetshBssidScanner（Send 要求）

2. tokio::task::spawn_blocking 执行扫描
   - 在独立线程执行阻塞 netsh 调用

3. 等待 JoinHandle 结果
   - 处理 panic/cancellation 错误

4. 记录指标（同同步流程）

5. 返回结果
```

### 3.3 指标计算

```rust
pub fn metrics(&self) -> ScanMetrics {
    let scan_count = self.scan_count.load(Ordering::Relaxed);
    let total_bssids_observed = self.total_bssids.load(Ordering::Relaxed);
    let last_scan_duration = *self.last_scan_duration.lock().unwrap();
    
    let estimated_rate_hz = last_scan_duration.map(|d| {
        let secs = d.as_secs_f64();
        if secs > 0.0 { 1.0 / secs } else { f64::INFINITY }
    });

    ScanMetrics { ... }
}
```

### 3.4 频率转换工具

```rust
mod wlan_ffi {
    /// kHz 频率 → 802.11 信道
    pub fn freq_khz_to_channel(frequency_khz: u32) -> u8 {
        let mhz = frequency_khz / 1000;
        match mhz {
            2412..=2472 => ((mhz - 2407) / 5) as u8,  // 2.4 GHz
            2484 => 14,                                // 信道 14
            5170..=5825 => ((mhz - 5000) / 5) as u8,  // 5 GHz
            5955..=7115 => ((mhz - 5950) / 5) as u8,  // 6 GHz
            _ => 0,
        }
    }

    /// kHz 频率 → 频段类型
    pub fn freq_khz_to_band(frequency_khz: u32) -> u8 {
        let mhz = frequency_khz / 1000;
        match mhz {
            5000..=5900 => 1,  // 5 GHz
            5925..=7200 => 2,  // 6 GHz
            _ => 0,            // 2.4 GHz
        }
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `NetshBssidScanner` | `crate::adapter::netsh_scanner` | Tier 1 实现包装 |
| `BssidObservation` | `crate::domain::bssid` | 扫描结果类型 |
| `WifiScanError` | `crate::error` | 错误类型 |
| `WlanScanPort` | `crate::port::WlanScanPort` | 端口 trait |

### 4.2 代码路径关系

```
lib.rs
  └── pub mod adapter
        └── adapter/mod.rs
              └── pub mod wlanapi_scanner
                    └── wlanapi_scanner.rs (本文件)
                          ├── 使用 adapter::netsh_scanner::NetshBssidScanner
                          ├── 使用 domain::bssid::BssidObservation
                          ├── 使用 error::WifiScanError
                          ├── 使用 port::WlanScanPort
                          └── 实现 WlanApiScanner

port/scan_port.rs
  └── trait WlanScanPort (本文件实现此 trait)
```

### 4.3 关键函数调用链

```
scan() [WlanScanPort::scan]
  └── scan_instrumented()
        ├── Instant::now()
        ├── inner.scan_sync() [NetshBssidScanner]
        ├── 更新原子计数器
        └── tracing::debug!()

scan_async() [feature = "wlanapi"]
  ├── NetshBssidScanner::new()
  ├── tokio::task::spawn_blocking()
  │     └── inner.scan_sync()
  └── 更新指标（同 scan_instrumented）

connected() [WlanScanPort::connected]
  ├── scan_instrumented()
  ├── sort_by(|a, b| b.rssi_dbm.cmp(&a.rssi_dbm))
  └── Ok(results.into_iter().next())

metrics()
  ├── AtomicU64::load(Relaxed)
  ├── Mutex::lock()
  └── 计算 estimated_rate_hz
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```rust
// Tier 1 包装
use crate::adapter::netsh_scanner::NetshBssidScanner;

// 域层类型
use crate::domain::bssid::BssidObservation;

// 错误类型
use crate::error::WifiScanError;

// 端口 trait
use crate::port::WlanScanPort;
```

### 5.2 标准库依赖

```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::time::{Duration, Instant};
```

### 5.3 可选依赖

```rust
// 仅在 "wlanapi" feature 启用时
#[cfg(feature = "wlanapi")]
use tokio::task::spawn_blocking;
```

### 5.4 外部系统依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `netsh.exe` | Windows 命令 | 通过 Tier 1 间接依赖 |
| `wlanapi.dll` | Windows DLL | 未来原生 FFI 依赖 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 实际频率未达目标 | 高 | 当前 ~2 Hz，目标 10-20 Hz，受限于 netsh |
| async 创建新 scanner | 中 | scan_async 创建新 NetshBssidScanner，非零成本 |
| Mutex poison | 低 | 使用 `into_inner` 处理 poisoned mutex |
| 连接检测启发式 | 低 | 使用信号最强作为连接 AP，可能不准确 |

### 6.2 边界情况处理

| 场景 | 处理方式 |
|------|----------|
| 首次扫描前调用 metrics | `last_scan_duration: None`, `estimated_rate_hz: None` |
| 扫描耗时为 0 | `estimated_rate_hz: f64::INFINITY` |
| async 任务 panic | 返回 `ScanFailed: "async scan task failed"` |
| async 任务取消 | 同上 |
| 空扫描结果 | 正常返回空 Vec，指标正常更新 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **原生 WLAN API FFI 实现**
   ```rust
   // 实现真正的 Tier 2，消除 netsh 开销
   impl WlanApiScanner {
       pub fn new_native() -> Result<Self, WifiScanError> {
           // 加载 wlanapi.dll
           // 调用 WlanOpenHandle
       }
   }
   ```

2. **连接检测改进**
   ```rust
   // 使用 WlanQueryInterface 获取当前连接信息
   fn connected_native(&self) -> Result<Option<BssidObservation>, WifiScanError> {
       // 调用 WlanQueryInterface with wlan_intf_opcode_current_connection
   }
   ```

3. **扫描触发**
   ```rust
   // 使用 WlanScan 主动触发扫描，而非依赖缓存
   pub fn scan_trigger(&self) -> Result<(), WifiScanError> {
       // 调用 WlanScan
   }
   ```

#### 6.3.2 中优先级

4. **指标增强**
   ```rust
   pub struct ScanMetrics {
       // 现有字段...
       pub avg_bssids_per_scan: f64,
       pub scan_duration_history: Vec<Duration>,  // 最近 N 次
       pub rate_trend: RateTrend,  // Improving/Stable/Degrading
   }
   ```

5. **并发扫描支持**
   ```rust
   // 支持多接口同时扫描
   pub async fn scan_all_interfaces(&self) -> Result<Vec<BssidObservation>, WifiScanError> {
       // 使用 WlanEnumInterfaces 获取所有接口
       // futures::future::join_all 并行扫描
   }
   ```

6. **事件驱动扫描**
   ```rust
   // 使用 WlanRegisterNotification 接收扫描完成通知
   pub async fn scan_with_notification(&self) -> Result<...> {
       // 注册通知，等待回调
   }
   ```

#### 6.3.3 低优先级

7. **缓存策略**
   ```rust
   // 智能缓存，避免过度扫描
   pub fn scan_with_cache(&self, max_age: Duration) -> Result<...> {
       // 如果上次扫描在 max_age 内，返回缓存结果
   }
   ```

8. **信号质量趋势**
   ```rust
   // 跟踪单个 BSSID 的信号变化趋势
   pub fn signal_trend(&self, bssid: &BssidId) -> Option<SignalTrend> {
       // 返回 Improving/Stable/Degrading
   }
   ```

### 6.4 测试覆盖

当前测试覆盖：
- ✅ 构造器创建（new/default）
- ✅ 零指标初始状态
- ✅ 频率转换（2.4/5/6 GHz）
- ✅ 频段分类
- ✅ WlanScanPort trait 实现检查
- ✅ Send + Sync 检查
- ✅ ScanMetrics Debug/Clone
- ✅ 速率估计计算

建议补充：
- ⬜ 实际扫描指标累积测试（需要 mock NetshBssidScanner）
- ⬜ async 扫描测试（需要 tokio runtime）
- ⬜ 并发扫描测试
- ⬜ 长时间运行指标稳定性测试
- ⬜ 原生 FFI 实现测试（未来）

---

## 7. 相关文档与参考

- **ADR-022**: BSSID Acquisition bounded context 设计
- **Windows WLAN API**: https://docs.microsoft.com/en-us/windows/win32/api/wlanapi/
- **WlanScan**: https://docs.microsoft.com/en-us/windows/win32/api/wlanapi/nf-wlanapi-wlanscan
- **WlanGetNetworkBssList**: https://docs.microsoft.com/en-us/windows/win32/api/wlanapi/nf-wlanapi-wlangetnetworkbsslist
- **DOT11_BSS_ENTRY**: https://docs.microsoft.com/en-us/windows/win32/nativewifi/dot11-bss-entry
- **Tokio spawn_blocking**: https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html
