# Linux WiFi Scanner 研究文档

## 文件信息
- **源文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/adapter/linux_scanner.rs`
- **文件大小**: 11,742 bytes
- **所属模块**: `wifi-densepose-wifiscan` crate - adapter 模块
- **平台限定**: Linux only (`#[cfg(target_os = "linux")]`)

---

## 1. 场景与职责

### 1.1 定位与目标
`LinuxIwScanner` 是 WiFi DensePose Rust 移植项目中 Linux 平台的 WiFi BSSID 扫描适配器。它是跨平台扫描架构中的 Linux 实现，与 Windows 的 `NetshBssidScanner` 和 macOS 的 `MacosCoreWlanScanner` 形成三足鼎立的平台适配层。

### 1.2 核心职责
1. **WiFi 扫描执行**: 通过调用 `iw` 命令行工具执行 WiFi 扫描
2. **扫描输出解析**: 解析 `iw dev <iface> scan` 的文本输出
3. **数据标准化**: 将平台特定的输出转换为统一的 `BssidObservation` 类型
4. **频率-信道转换**: 将 MHz 频率转换为 802.11 信道号
5. **信号强度处理**: 将 dBm 信号强度转换为百分比

### 1.3 架构角色
在六边形架构中，本模块属于**适配器层(Adapter)**：
- 实现端口: 间接实现 `WlanScanPort` trait（通过返回 `Vec<BssidObservation>`）
- 依赖域层: `BssidId`, `BssidObservation`, `BandType`, `RadioType`
- 依赖错误层: `WifiScanError`

---

## 2. 功能点目的

### 2.1 扫描模式支持

| 模式 | 命令 | 权限要求 | 用途 |
|------|------|----------|------|
| 主动扫描 | `iw dev <iface> scan` | CAP_NET_ADMIN (root) | 触发新扫描，获取最新结果 |
| 缓存扫描 | `iw dev <iface> scan dump` | 可能无需 root | 读取缓存结果，避免权限要求 |

### 2.2 解析字段映射

`iw` 输出字段到 `BssidObservation` 的映射：

| iw 输出字段 | 解析目标 | 示例 |
|-------------|----------|------|
| `BSS aa:bb:cc:dd:ee:ff` | BSSID (MAC) | `aa:bb:cc:dd:ee:ff` |
| `SSID: <name>` | SSID | `HomeNetwork` |
| `signal: -52.00 dBm` | RSSI (dBm) | `-52.0` |
| `freq: 5180` | 频率 (MHz) | `5180` → channel 36 |
| `DS Parameter set: channel 6` | 信道号 | `6` |

### 2.3 支持的频段

- **2.4 GHz**: 信道 1-14 (2412-2484 MHz)
- **5 GHz**: 信道 36-177 (5170-5885 MHz)
- **6 GHz (Wi-Fi 6E)**: 信道 1-233 (5955-7115 MHz)

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// Linux 无线扫描器
pub struct LinuxIwScanner {
    interface: String,  // 无线接口名，如 "wlan0", "wlp2s0"
    use_dump: bool,     // 是否使用缓存模式 (scan dump)
}

/// BSS 段落累加器（解析中间状态）
#[derive(Default)]
struct BssStanza {
    bssid: Option<String>,
    ssid: Option<String>,
    signal_dbm: Option<f64>,
    freq_mhz: Option<u32>,
    channel: Option<u8>,
}
```

### 3.2 关键流程

#### 扫描执行流程 (`scan_sync`)
```
1. 构建 iw 命令参数
   - use_dump=false: ["dev", "wlan0", "scan"]
   - use_dump=true:  ["dev", "wlan0", "scan", "dump"]
   
2. 执行 Command::new("iw").args(...).output()

3. 检查退出状态码
   - 失败: 返回 WifiScanError::ScanFailed (包含 stderr)
   
4. 解析 stdout 文本
   - 调用 parse_iw_scan_output()
   
5. 返回 Vec<BssidObservation>
```

#### 解析流程 (`parse_iw_scan_output`)
```
1. 逐行遍历输出

2. 检测 BSS 段落开始 (行首 "BSS ")
   - 刷新前一个段落 (如果存在)
   - 解析 MAC 地址 (提取前17个字符的 hex:hex:hex:hex:hex:hex 格式)
   - 创建新的 BssStanza

3. 处理缩进行 (属于当前 BSS)
   - "SSID:" → 提取 SSID
   - "signal:" → 解析 dBm 值
   - "freq:" → 解析 MHz 频率
   - "DS Parameter set: channel" → 解析信道号

4. 刷新最后一个段落

5. 返回结果向量
```

### 3.3 频率到信道转换算法

```rust
fn freq_to_channel(freq_mhz: u32) -> u8 {
    match freq_mhz {
        // 2.4 GHz: channels 1-14
        2412..=2472 => ((freq_mhz - 2407) / 5) as u8,
        2484 => 14,  // 特殊信道 14 (日本)
        // 5 GHz: channels 36-177
        5170..=5885 => ((freq_mhz - 5000) / 5) as u8,
        // 6 GHz (Wi-Fi 6E)
        5955..=7115 => ((freq_mhz - 5950) / 5) as u8,
        _ => 0,  // 未知频率
    }
}
```

**算法原理**: 802.11 信道间隔为 5 MHz，通过减去频段基准值后除以 5 得到信道号。

### 3.4 信号强度转换

```rust
// dBm 转百分比 (线性映射)
let signal_pct = ((rssi_dbm + 100.0) * 2.0).clamp(0.0, 100.0);

// 解析 "-52.00 dBm" 格式
fn parse_signal_dbm(s: &str) -> Option<f64> {
    let num_part = s.split_whitespace().next()?;
    num_part.parse().ok()
}
```

### 3.5 无线电类型推断

```rust
fn infer_radio_type_from_freq(freq_mhz: u32) -> RadioType {
    match freq_mhz {
        5955..=7115 => RadioType::Ax, // 6 GHz → Wi-Fi 6E
        5170..=5885 => RadioType::Ac, // 5 GHz → likely 802.11ac
        _ => RadioType::N,            // 2.4 GHz → at least 802.11n
    }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BssidId` | `crate::domain::bssid` | MAC 地址标识符 |
| `BssidObservation` | `crate::domain::bssid` | 扫描观测结果 |
| `BandType` | `crate::domain::bssid` | 频段枚举 (2.4/5/6 GHz) |
| `RadioType` | `crate::domain::bssid` | 无线电类型 (N/Ac/Ax/Be) |
| `WifiScanError` | `crate::error` | 错误类型定义 |

### 4.2 代码路径关系

```
lib.rs
  └── pub mod adapter
        └── adapter/mod.rs
              └── #[cfg(target_os = "linux")] pub mod linux_scanner
                    └── linux_scanner.rs (本文件)
                          ├── 使用 domain::bssid::*
                          ├── 使用 error::WifiScanError
                          └── 实现 LinuxIwScanner
```

### 4.3 关键函数调用链

```
scan_sync()
  ├── Command::new("iw").output()  [系统调用]
  └── parse_iw_scan_output()
        ├── 逐行解析
        ├── BssStanza::flush()
        │     ├── BssidId::parse()   [domain/bssid.rs]
        │     ├── freq_to_channel()  [本文件]
        │     └── infer_radio_type_from_freq() [本文件]
        └── Ok(results)
```

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `iw` | 系统命令 | Linux wireless configuration utility |
| `CAP_NET_ADMIN` | Linux Capability | 执行扫描所需的权限 |

### 5.2 标准库依赖

```rust
use std::process::Command;  // 进程执行
use std::time::Instant;     // 时间戳
```

### 5.3 crate 依赖

```rust
// 域层类型
use crate::domain::bssid::{BandType, BssidId, BssidObservation, RadioType};
// 错误类型
use crate::error::WifiScanError;
```

### 5.4 平台编译条件

```rust
// 仅在 Linux 平台编译
#[cfg(target_os = "linux")]
pub mod linux_scanner;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 权限要求 | 高 | `iw scan` 需要 root/CAP_NET_ADMIN |
| 接口命名差异 | 中 | Linux 接口名可能是 `wlan0`, `wlp2s0`, `wlp3s0` 等 |
| iw 工具未安装 | 高 | 某些最小化系统可能未安装 `iw` |
| 输出格式变化 | 低 | `iw` 输出格式可能随版本变化 |
| 缓存数据陈旧 | 中 | `scan dump` 模式可能返回过时数据 |

### 6.2 边界情况处理

| 场景 | 处理方式 |
|------|----------|
| 空输出 | 返回空 Vec |
| 缺少 SSID | 默认为空字符串 `""` |
| 缺少 DS Parameter | 从 freq 推导信道 |
| 未知频率 | channel = 0, band = Band6GHz (fallback) |
| 信号解析失败 | 默认 -90.0 dBm |
| MAC 解析失败 | 跳过该 BSS 段落 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **自动接口检测**
   ```rust
   // 建议: 添加接口自动发现
   pub fn auto_detect_interface() -> Result<String, WifiScanError> {
       // 解析 `iw dev` 输出获取第一个无线接口
   }
   ```

2. **权限降级方案**
   - 实现 polkit 集成，允许非 root 用户执行扫描
   - 或使用 setcap 配置 `CAP_NET_ADMIN`

3. **错误细分**
   - 区分 "iw 未安装" vs "权限不足" vs "接口不存在"

#### 6.3.2 中优先级

4. **异步支持**
   - 参考 `wlanapi_scanner.rs` 添加 `tokio::task::spawn_blocking` 包装

5. **扫描指标**
   - 添加扫描计数、耗时统计（如 Tier 2 scanner）

6. **多接口支持**
   - 支持同时扫描多个无线接口

#### 6.3.3 低优先级

7. **nl80211 原生接口**
   - 未来可考虑使用 `nl80211` netlink 接口替代 `iw` 子进程
   - 避免进程创建开销，提高扫描频率

8. **D-Bus 集成**
   - 通过 NetworkManager D-Bus API 获取缓存扫描结果
   - 无需 root 权限

### 6.4 测试覆盖

当前测试覆盖：
- ✅ 基本 BSS 段落解析
- ✅ 多频段频率转换
- ✅ 信号值解析
- ✅ 空输出处理
- ✅ 缺失字段回退

建议补充：
- ⬜ 权限错误处理测试
- ⬜ 接口不存在错误测试
- ⬜ 大输出性能测试
- ⬜ 并发扫描测试

---

## 7. 相关文档与参考

- **ADR-022**: BSSID Acquisition bounded context 设计
- **iw 文档**: https://wireless.wiki.kernel.org/en/users/documentation/iw
- **802.11 信道**: https://en.wikipedia.org/wiki/List_of_WLAN_channels
- **Linux Wireless**: https://wireless.wiki.kernel.org/
