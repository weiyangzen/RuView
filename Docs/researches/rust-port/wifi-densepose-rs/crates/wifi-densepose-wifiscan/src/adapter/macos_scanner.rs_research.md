# macOS WiFi Scanner 研究文档

## 文件信息
- **源文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/adapter/macos_scanner.rs`
- **文件大小**: 12,717 bytes
- **所属模块**: `wifi-densepose-wifiscan` crate - adapter 模块
- **平台限定**: macOS only (`#[cfg(target_os = "macos")]`)
- **关联 ADR**: ADR-025 (ORCA — macOS CoreWLAN WiFi Sensing)

---

## 1. 场景与职责

### 1.1 定位与目标
`MacosCoreWlanScanner` 是 WiFi DensePose Rust 移植项目中 macOS 平台的 WiFi BSSID 扫描适配器。它通过调用 Swift 编写的辅助二进制文件 `mac_wifi` 与 Apple 的 CoreWLAN 框架交互，解决了 macOS Sonoma 14.4+ 移除 `airport` CLI 工具后的扫描需求。

### 1.2 核心职责
1. **WiFi 扫描执行**: 调用 `mac_wifi` Swift 辅助程序执行扫描
2. **JSON 输出解析**: 解析 Swift 辅助程序输出的 JSON Lines 格式
3. **BSSID 脱敏处理**: 处理 macOS 对 BSSID 的隐私脱敏（生成合成 MAC）
4. **数据标准化**: 转换为统一的 `BssidObservation` 类型
5. **轻量级 JSON 解析**: 无 serde 依赖的手动 JSON 字段提取

### 1.3 架构角色
在六边形架构中，本模块属于**适配器层(Adapter)**：
- 实现端口: 间接实现 `WlanScanPort` trait
- 依赖域层: `BssidId`, `BssidObservation`, `BandType`, `RadioType`
- 依赖错误层: `WifiScanError`

### 1.4 历史背景
- **macOS Sonoma 14.4+**: Apple 移除了 `/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport` CLI 工具
- **CoreWLAN**: 官方框架，但为 Swift/Objective-C，无稳定 C ABI
- **解决方案**: 通过 Swift 辅助二进制文件桥接，输出 JSON Lines

---

## 2. 功能点目的

### 2.1 BSSID 隐私脱敏处理

macOS Sonoma+ 对 WiFi 扫描实施了隐私保护：
- **脱敏表现**: BSSID 返回为 `00:00:00:00:00:00`
- **触发条件**: 应用未持有 `com.apple.wifi.scan` entitlement
- **解决方案**: 生成确定性合成 MAC

### 2.2 合成 MAC 算法

```rust
fn synthetic_bssid(ssid: &str, channel: u8) -> BssidId {
    // 使用 FNV-1a 64-bit 哈希算法
    let mut hash: u64 = 0xcbf2_9ce4_8422_2325;  // FNV offset basis
    for &byte in ssid.as_bytes() {
        hash ^= u64::from(byte);
        hash = hash.wrapping_mul(0x0100_0000_01b3);  // FNV prime
    }
    hash ^= u64::from(channel);
    hash = hash.wrapping_mul(0x0100_0000_01b3);

    let bytes = hash.to_le_bytes();
    let mut mac = [bytes[0], bytes[1], bytes[2], bytes[3], bytes[4], bytes[5]];

    // 设置本地管理位 (bit 1)，清除组播位 (bit 0)
    // 确保合成 MAC 不会与真实 OUI 冲突
    mac[0] = (mac[0] | 0x02) & 0xFE;

    BssidId(mac)
}
```

**设计要点**:
- **确定性**: 相同 SSID + 信道 → 相同 MAC（便于追踪）
- **唯一性**: 不同 SSID 或信道 → 不同 MAC
- **合规性**: 本地管理位设置，避免与真实 MAC 冲突

### 2.3 JSON Lines 格式

Swift 辅助程序输出格式：
```json
{"ssid":"MyNetwork","bssid":"aa:bb:cc:dd:ee:ff","rssi":-52,"noise":-90,"channel":36,"band":"5GHz"}
{"ssid":"GuestWifi","bssid":"00:00:00:00:00:00","rssi":-65,"noise":-88,"channel":149,"band":"5GHz"}
```

解析字段映射：
| JSON 字段 | 目标类型 | 说明 |
|-----------|----------|------|
| `ssid` | `String` | 网络名称 |
| `bssid` | `BssidId` | MAC 地址（可能脱敏） |
| `rssi` | `f64` | 信号强度 (dBm) |
| `channel` | `u8` | 802.11 信道号 |
| `band` | 忽略 | 从信道推导 |

### 2.4 轻量级 JSON 解析

为避免引入 `serde_json` 依赖，实现手动 JSON 字段提取器：

```rust
fn extract_string_field(json: &str, key: &str) -> Option<String>
fn extract_number_field(json: &str, key: &str) -> Option<f64>
```

**实现特点**:
- 简单字符串匹配 `"key":"value"`
- 处理转义引号
- 数字解析支持科学计数法

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// macOS CoreWLAN 扫描器
pub struct MacosCoreWlanScanner {
    helper_path: String,  // Swift 辅助二进制路径，默认 "mac_wifi"
}

// 实现方法
impl MacosCoreWlanScanner {
    pub fn new() -> Self                    // 默认路径 "mac_wifi"
    pub fn with_path(path) -> Self          // 指定路径
    pub fn scan_sync() -> Result<Vec<BssidObservation>, WifiScanError>
}
```

### 3.2 关键流程

#### 扫描执行流程 (`scan_sync`)
```
1. 执行 Command::new(&self.helper_path).arg("--scan-once").output()

2. 检查退出状态码
   - 失败: 返回 WifiScanError::ScanFailed
   
3. 解析 stdout (JSON Lines)
   - 调用 parse_macos_scan_output()
   
4. 返回 Vec<BssidObservation>
```

#### 解析流程 (`parse_macos_scan_output`)
```
1. 逐行遍历输出

2. 过滤非 JSON 行
   - 跳过空行
   - 跳过不以 '{' 开头的行

3. 解析每行 JSON
   - extract_string_field(line, "ssid")
   - extract_string_field(line, "bssid")
   - extract_number_field(line, "rssi")
   - extract_number_field(line, "channel")

4. 解析 BSSID
   - 调用 resolve_bssid(bssid_str, ssid, channel)
   - 如果是 00:00:00:00:00:00，生成合成 MAC

5. 构建 BssidObservation
   - 信道 → BandType
   - 信道 → RadioType (推断)
   - RSSI → signal_pct 转换
```

### 3.3 BSSID 解析与合成

```rust
fn resolve_bssid(bssid_str: &str, ssid: &str, channel: u8) -> Option<BssidId> {
    // 尝试解析真实 BSSID
    if let Ok(id) = BssidId::parse(bssid_str) {
        // 检查是否为脱敏 MAC
        if id.0 != [0, 0, 0, 0, 0, 0] {
            return Some(id);
        }
    }

    // 生成合成 BSSID
    Some(synthetic_bssid(ssid, channel))
}
```

### 3.4 无线电类型推断

```rust
fn infer_radio_type(channel: u8) -> RadioType {
    match channel {
        36..=177 => RadioType::Ac,  // 5 GHz → likely 802.11ac
        _ => RadioType::N,          // 2.4 GHz → at least 802.11n
    }
}
```

**注意**: CoreWLAN 不直接报告无线电类型，只能基于信道推断。

### 3.5 信号强度转换

```rust
// RSSI (dBm) → 百分比
let signal_pct = ((rssi + 100.0) * 2.0).clamp(0.0, 100.0);

// 映射关系:
// -50 dBm → 100%
// -100 dBm → 0%
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖

| 依赖项 | 路径 | 用途 |
|--------|------|------|
| `BssidId` | `crate::domain::bssid` | MAC 地址标识符 |
| `BssidObservation` | `crate::domain::bssid` | 扫描观测结果 |
| `BandType` | `crate::domain::bssid` | 频段枚举 |
| `RadioType` | `crate::domain::bssid` | 无线电类型 |
| `WifiScanError` | `crate::error` | 错误类型 |

### 4.2 外部依赖

| 依赖项 | 说明 |
|--------|------|
| `mac_wifi` | Swift 辅助二进制，需单独编译安装 |

### 4.3 代码路径关系

```
lib.rs
  └── pub mod adapter
        └── adapter/mod.rs
              └── #[cfg(target_os = "macos")] pub mod macos_scanner
                    └── macos_scanner.rs (本文件)
                          ├── 使用 domain::bssid::*
                          ├── 使用 error::WifiScanError
                          └── 实现 MacosCoreWlanScanner
```

### 4.4 关键函数调用链

```
scan_sync()
  ├── Command::new("mac_wifi").arg("--scan-once").output()
  └── parse_macos_scan_output()
        ├── 逐行解析
        └── parse_json_line()
              ├── extract_string_field() / extract_number_field()
              ├── resolve_bssid()
              │     ├── BssidId::parse()
              │     └── synthetic_bssid() [FNV-1a 哈希]
              └── 构建 BssidObservation
```

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `mac_wifi` | 外部二进制 | Swift 编写的 CoreWLAN 桥接程序 |
| CoreWLAN | macOS 框架 | Apple 官方 WiFi 框架 |

### 5.2 Swift 辅助程序

**源码位置**: `v1/src/sensing/mac_wifi.swift`

**编译要求**:
```bash
swiftc mac_wifi.swift -o mac_wifi
```

**部署方式**:
- 放置于 `$PATH` 中的任意位置
- 或通过 `with_path()` 指定完整路径

### 5.3 标准库依赖

```rust
use std::process::Command;  // 进程执行
use std::time::Instant;     // 时间戳
```

### 5.4 crate 依赖

```rust
use crate::domain::bssid::{BandType, BssidId, BssidObservation, RadioType};
use crate::error::WifiScanError;
```

### 5.5 平台编译条件

```rust
// 仅在 macOS 平台编译
#[cfg(target_os = "macos")]
pub mod macos_scanner;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 辅助程序未安装 | 高 | `mac_wifi` 必须单独编译安装 |
| BSSID 脱敏 | 中 | macOS Sonoma+ 默认脱敏，影响设备识别 |
| CoreWLAN 权限 | 中 | 需要 Location Services 权限 |
| 合成 MAC 冲突 | 低 | 理论上可能，实际概率极低 |
| JSON 解析限制 | 低 | 手动解析不支持嵌套结构 |

### 6.2 边界情况处理

| 场景 | 处理方式 |
|------|----------|
| 辅助程序未找到 | ProcessError: "failed to run mac_wifi helper" |
| 空输出 | 返回空 Vec |
| 无效 JSON 行 | 静默跳过 |
| 脱敏 BSSID | 生成合成 MAC |
| 缺失字段 | 跳过该行 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **辅助程序分发**
   - 将 `mac_wifi` 作为 crate 的 build script 自动编译
   - 或提供 Homebrew formula 便于安装

2. **Entitlement 文档**
   - 文档化如何申请 `com.apple.wifi.scan` entitlement
   - 提供真实 BSSID 获取的指引

3. **权限处理**
   - 检测 Location Services 权限状态
   - 提供友好的错误提示

#### 6.3.2 中优先级

4. **异步支持**
   - 添加 `scan_async()` 方法
   - 使用 `tokio::task::spawn_blocking`

5. **扫描指标**
   - 添加扫描计数、耗时统计

6. **缓存支持**
   - CoreWLAN 支持获取缓存扫描结果
   - 无需每次触发新扫描

#### 6.3.3 低优先级

7. **原生 FFI**
   - 探索直接调用 CoreWLAN 的 Objective-C runtime
   - 消除辅助二进制依赖

8. **合成 MAC 改进**
   - 考虑使用更安全的哈希算法（如 SHA-256）
   - 当前 FNV-1a 足够但非密码学安全

### 6.4 测试覆盖

当前测试覆盖：
- ✅ 有效输出解析
- ✅ 脱敏 BSSID 合成
- ✅ 合成 MAC 确定性
- ✅ 空/垃圾行处理
- ✅ 字符串/数字字段提取
- ✅ 信号百分比钳制

建议补充：
- ⬜ 辅助程序未找到错误测试
- ⬜ 权限拒绝错误测试
- ⬜ 大规模输出性能测试
- ⬜ 特殊字符 SSID 测试

---

## 7. 相关文档与参考

- **ADR-025**: ORCA — macOS CoreWLAN WiFi Sensing
- **Apple CoreWLAN**: https://developer.apple.com/documentation/corewlan
- **FNV-1a 哈希**: http://www.isthe.com/chongo/tech/comp/fnv/
- **MAC 地址格式**: https://en.wikipedia.org/wiki/MAC_address
- **Swift 编译**: https://swift.org/download/
