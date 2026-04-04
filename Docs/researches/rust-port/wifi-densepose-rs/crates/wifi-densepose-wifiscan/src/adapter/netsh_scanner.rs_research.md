# Windows Netsh Scanner 研究文档

## 文件信息
- **源文件**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/adapter/netsh_scanner.rs`
- **文件大小**: 38,399 bytes (约 1168 行)
- **所属模块**: `wifi-densepose-wifiscan` crate - adapter 模块
- **平台限定**: Windows (Tier 1 扫描器)
- **关联 ADR**: ADR-022 (BSSID Acquisition)

---

## 1. 场景与职责

### 1.1 定位与目标
`NetshBssidScanner` 是 WiFi DensePose Rust 移植项目中 Windows 平台的 Tier 1 WiFi BSSID 扫描适配器。它是 ADR-022 中定义的**基础级扫描实现**，通过调用 Windows 内置的 `netsh` 命令行工具获取 WiFi 网络信息。

### 1.2 核心职责
1. **WiFi 扫描执行**: 调用 `netsh wlan show networks mode=bssid` 命令
2. **文本输出解析**: 解析 netsh 的格式化文本输出
3. **多 SSID/BSSID 处理**: 处理一个 SSID 对应多个 BSSID 的场景（多 AP 部署）
4. **数据标准化**: 将 Windows 特定的格式转换为统一的 `BssidObservation` 类型
5. **信号转换**: 将百分比信号强度转换为 dBm

### 1.3 架构角色
在六边形架构中，本模块属于**适配器层(Adapter)**：
- **实现端口**: 同步扫描接口（非 async `WlanScanPort` trait）
- **依赖域层**: `BssidId`, `BssidObservation`, `BandType`, `RadioType`
- **依赖错误层**: `WifiScanError`
- **被依赖**: `WlanApiScanner` (Tier 2) 包装本实现

### 1.4 设计决策

**为何使用同步接口？**
```rust
// 文档注释明确说明:
// "This adapter is intentionally synchronous. It does **not** implement the
// async [`WlanScanPort`](crate::port::WlanScanPort) trait so that callers
// who only need blocking scans can avoid pulling in an async runtime."
```

- 避免强制依赖 async runtime
- 调用者可使用 `tokio::task::spawn_blocking` 轻松包装
- 保持轻量级，最小化依赖

---

## 2. 功能点目的

### 2.1 Tier 1 vs Tier 2

| 特性 | Tier 1 (NetshBssidScanner) | Tier 2 (WlanApiScanner) |
|------|---------------------------|------------------------|
| 实现方式 | netsh 子进程 | 包装 Tier 1，未来原生 FFI |
| 扫描频率 | ~2 Hz | 目标 10-20 Hz |
| 性能瓶颈 | 进程创建开销 | 消除进程开销 |
| 接口 | 同步 | 同步 + 异步 |
| 指标 | 无 | 扫描计数、耗时、速率估计 |

### 2.2 Netsh 输出格式解析

**示例输出**:
```
SSID 1 : NETGEAR85-5G
    Network type            : Infrastructure
    Authentication          : WPA2-Personal
    Encryption              : CCMP
    BSSID 1                 : d8:32:14:b0:a0:3e
         Signal             : 84%
         Radio type         : 802.11ax
         Band               : 5 GHz
         Channel            : 48

    BSSID 2                 : d8:32:14:b0:a0:3d
         Signal             : 86%
         Radio type         : 802.11n
         Band               : 2.4 GHz
         Channel            : 5
```

**解析字段映射**:

| Netsh 字段 | 解析目标 | 转换逻辑 |
|------------|----------|----------|
| `SSID N : <name>` | SSID | 字符串提取 |
| `BSSID N : <mac>` | BSSID | MAC 解析 |
| `Signal : N%` | signal_pct | 百分比值 |
| `Radio type : 802.11xx` | RadioType | 字符串匹配 |
| `Band : X GHz` | BandType | 频段识别 |
| `Channel : N` | channel | 整数解析 |

### 2.3 信号强度转换

Windows 报告信号为百分比，需要转换为 dBm：

```rust
// BssidObservation::pct_to_dbm
pub fn pct_to_dbm(pct: f64) -> f64 {
    (pct / 2.0) - 100.0
}

// 映射关系:
// 100% → -50 dBm
// 0%   → -100 dBm
// 50%  → -75 dBm
```

### 2.4 多 BSSID 处理

一个 SSID 可能对应多个 BSSID（多 AP 部署、双频路由器）：

```
SSID 1 : HomeNet
    BSSID 1 : aa:bb:cc:dd:ee:01  (2.4 GHz)
    BSSID 2 : aa:bb:cc:dd:ee:02  (5 GHz)
    BSSID 3 : aa:bb:cc:dd:ee:03  (6 GHz)
```

解析器维护状态机：
- 当前 SSID 上下文
- 当前 BSSID 块累加器
- 遇到新 SSID 或新 BSSID 时刷新前一个块

---

## 3. 具体技术实现

### 3.1 核心数据结构

```rust
/// 同步 WiFi 扫描器（netsh 包装）
pub struct NetshBssidScanner;

/// BSSID 块累加器（解析中间状态）
#[derive(Default)]
struct BssidBlock {
    mac: Option<BssidId>,
    signal_pct: Option<f64>,
    radio_type: Option<RadioType>,
    band: Option<BandType>,
    channel: Option<u8>,
}
```

### 3.2 关键流程

#### 扫描执行流程 (`scan_sync`)
```
1. 执行 Command::new("netsh")
       .args(["wlan", "show", "networks", "mode=bssid"])
       .output()

2. 检查退出状态码
   - 失败: 返回 WifiScanError::ScanFailed
   
3. 解析 stdout
   - 调用 parse_netsh_output()
   
4. 返回 Vec<BssidObservation>
```

#### 解析流程 (`parse_netsh_output`)
```
1. 初始化状态
   - current_ssid = ""
   - current_block = None
   - results = Vec::new()

2. 逐行遍历输出
   a. 尝试解析 SSID 行
      - 成功: 刷新当前 block，更新 current_ssid
   
   b. 尝试解析 BSSID 行
      - 成功: 刷新当前 block，创建新 block
      - 失败但看起来像 BSSID 行: 创建空 block（消耗后续字段）
   
   c. 如果在 block 内，尝试解析字段
      - Signal: 提取百分比
      - Radio type: 映射到 RadioType
      - Band: 映射到 BandType
      - Channel: 提取信道号

3. 刷新最后一个 block

4. 返回 results
```

### 3.3 行解析器详解

#### SSID 行解析
```rust
fn try_parse_ssid_line(line: &str) -> Option<String> {
    let upper = line.to_ascii_uppercase();
    // 必须以 "SSID" 开头，但不能以 "BSSID" 开头
    if !upper.starts_with("SSID") || upper.starts_with("BSSID") {
        return None;
    }
    let (_key, value) = split_kv(line)?;
    Some(value.to_owned())
}
```

**匹配示例**:
- `SSID 1 : MyNetwork` → `Some("MyNetwork")`
- `SSID 1 :` → `Some("")` (隐藏网络)
- `BSSID 1 : aa:bb:cc:...` → `None` (正确排除)

#### BSSID 行解析
```rust
fn try_parse_bssid_line(line: &str) -> Option<BssidId> {
    let upper = line.to_ascii_uppercase();
    if !upper.starts_with("BSSID") {
        return None;
    }
    let (_key, mac_str) = split_kv(line)?;
    BssidId::parse(mac_str.trim()).ok()
}
```

#### 键值分割
```rust
fn split_kv(line: &str) -> Option<(&str, &str)> {
    // 优先匹配 " : " (空格-冒号-空格)
    if let Some(idx) = line.find(" : ") {
        let key = line[..idx].trim();
        let value = line[idx + 3..].trim();
        return Some((key, value));
    }
    // 回退到 " :" (行尾空值)
    if let Some(stripped) = line.strip_suffix(" :") {
        let key = stripped.trim();
        return Some((key, ""));
    }
    None
}
```

**设计要点**: 使用 `" : "` 而非简单 `':'` 避免误分割 MAC 地址中的冒号。

### 3.4 字段解析器

| 函数 | 输入示例 | 输出 |
|------|----------|------|
| `try_parse_signal_line` | `Signal : 84%` | `Some(84.0)` |
| `try_parse_radio_type_line` | `Radio type : 802.11ax` | `Some(RadioType::Ax)` |
| `try_parse_band_line` | `Band : 5 GHz` | `Some(BandType::Band5GHz)` |
| `try_parse_channel_line` | `Channel : 48` | `Some(48)` |

### 3.5 RadioType 解析

```rust
impl RadioType {
    pub fn from_netsh_str(s: &str) -> Option<Self> {
        let lower = s.trim().to_ascii_lowercase();
        if lower.contains("802.11be") || lower.contains("be") {
            Some(Self::Be)
        } else if lower.contains("802.11ax") || lower.contains("ax") || lower.contains("wi-fi 6") {
            Some(Self::Ax)
        } else if lower.contains("802.11ac") || lower.contains("ac") || lower.contains("wi-fi 5") {
            Some(Self::Ac)
        } else if lower.contains("802.11n") || lower.contains("wi-fi 4") {
            Some(Self::N)
        } else {
            None
        }
    }
}
```

### 3.6 BandType 解析

```rust
fn try_parse_band_line(line: &str) -> Option<BandType> {
    let upper = line.to_ascii_uppercase();
    if !upper.starts_with("BAND") {
        return None;
    }
    let (_key, value) = split_kv(line)?;
    let v = value.to_ascii_lowercase();
    if v.contains("2.4") {
        Some(BandType::Band2_4GHz)
    } else if v.contains('5') && !v.contains('6') {
        Some(BandType::Band5GHz)
    } else if v.contains('6') {
        Some(BandType::Band6GHz)
    } else {
        None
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
| `BandType` | `crate::domain::bssid` | 频段枚举 |
| `RadioType` | `crate::domain::bssid` | 无线电类型 |
| `WifiScanError` | `crate::error` | 错误类型 |

### 4.2 代码路径关系

```
lib.rs
  └── pub mod adapter
        └── adapter/mod.rs
              ├── pub(crate) mod netsh_scanner
              └── pub use netsh_scanner::NetshBssidScanner
                    └── netsh_scanner.rs (本文件)
                          ├── 使用 domain::bssid::*
                          ├── 使用 error::WifiScanError
                          └── 实现 NetshBssidScanner

adapter/wlanapi_scanner.rs
  └── 使用 NetshBssidScanner 作为 inner
```

### 4.3 关键函数调用链

```
scan_sync()
  ├── Command::new("netsh").args([...]).output()
  └── parse_netsh_output()
        ├── 逐行解析
        │     ├── try_parse_ssid_line()
        │     ├── try_parse_bssid_line()
        │     │     └── BssidId::parse()
        │     ├── try_parse_signal_line()
        │     ├── try_parse_radio_type_line()
        │     │     └── RadioType::from_netsh_str()
        │     ├── try_parse_band_line()
        │     └── try_parse_channel_line()
        └── BssidBlock::into_observation()
              └── BssidObservation::pct_to_dbm()
```

---

## 5. 依赖与外部交互

### 5.1 外部系统依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `netsh.exe` | Windows 内置命令 | 网络配置命令行工具 |
| WLAN AutoConfig | Windows 服务 | 提供 WiFi 扫描数据 |

### 5.2 标准库依赖

```rust
use std::process::Command;  // 进程执行
use std::time::Instant;     // 时间戳
```

### 5.3 crate 依赖

```rust
use crate::domain::bssid::{BandType, BssidId, BssidObservation, RadioType};
use crate::error::WifiScanError;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 严重程度 | 说明 |
|------|----------|------|
| 扫描频率限制 | 高 | netsh 缓存导致 ~10s 刷新间隔 |
| 进程创建开销 | 中 | 每次扫描创建新进程 |
| 本地化输出 | 中 | 非英文 Windows 输出格式可能不同 |
| 驱动差异 | 低 | 不同 WLAN 驱动输出格式可能有差异 |
| 无原生异步 | 低 | 需要 spawn_blocking 包装 |

### 6.2 边界情况处理

| 场景 | 处理方式 |
|------|----------|
| 空输出 | 返回空 Vec |
| 无网络消息 | 返回空 Vec (graceful) |
| 适配器断开 | 返回空 Vec |
| 隐藏 SSID | SSID 为空字符串 `""` |
| 信号 0% | 转换为 -100 dBm |
| 信号 100% | 转换为 -50 dBm |
| 缺少信道 | 默认 0，从其他字段推断 band |
| 缺少 band | 从信道推断 |
| 缺少 radio | 默认 RadioType::N |
| 无效 MAC | 跳过该 BSSID |
| Unicode SSID | 支持 UTF-8 |
| SSID 含冒号 | 正确处理（split_kv 使用 " : "）|
| Windows CRLF | 正确处理 |

### 6.3 改进建议

#### 6.3.1 高优先级

1. **本地化支持**
   ```rust
   // 建议: 检测系统语言，支持多语言解析
   pub fn with_locale(locale: &str) -> Self { ... }
   ```

2. **错误细分**
   - 区分 "netsh 未找到" vs "WLAN 服务未运行" vs "无适配器"

3. **缓存刷新**
   ```rust
   // 建议: 尝试触发扫描刷新缓存
   pub fn scan_sync_with_refresh(&self) -> Result<...> {
       // 先执行 "netsh wlan refresh"
       // 再执行 scan
   }
   ```

#### 6.3.2 中优先级

4. **性能优化**
   - 复用进程池（但 netsh 是命令行工具，难以实现）
   - 考虑使用 PowerShell 模块（可能更快）

5. **字段增强**
   - 解析 Authentication/Encryption 字段
   - 解析 Beacon interval 等高级字段

6. **连接状态**
   ```rust
   // 建议: 实现 connected() 方法
   pub fn connected(&self) -> Result<Option<BssidObservation>, WifiScanError> {
       // 解析 "netsh wlan show interfaces"
   }
   ```

#### 6.3.3 低优先级

7. **Wlanapi 迁移**
   - 这是 Tier 2 的目标，本模块保持 Tier 1 作为 fallback

8. **测试增强**
   - 添加真实 netsh 输出样本测试
   - 添加性能基准测试

### 6.4 测试覆盖分析

当前测试覆盖 (约 80+ 个测试用例)：

**完整解析测试**:
- ✅ 样本输出解析（3 个 BSSID）
- ✅ 多 SSID/多 BSSID 场景
- ✅ 三频输出（2.4/5/6 GHz）

**边界情况**:
- ✅ 空输出
- ✅ 仅空白字符
- ✅ 无网络消息
- ✅ 适配器断开

**信号边界**:
- ✅ 0%, 1%, 100%
- ✅ 无百分号

**SSID 边界**:
- ✅ 隐藏 SSID（空名称）
- ✅ Unicode SSID
- ✅ 含冒号的 SSID

**字段缺失**:
- ✅ 缺少 signal
- ✅ 缺少 channel
- ✅ 缺少 radio_type
- ✅ 缺少 band

**格式边界**:
- ✅ Windows CRLF
- ✅ 接口头前缀
- ✅ 额外空白填充

**行解析器单元测试**:
- ✅ split_kv 各种场景
- ✅ try_parse_ssid_line
- ✅ try_parse_bssid_line
- ✅ try_parse_signal_line
- ✅ try_parse_band_line
- ✅ try_parse_radio_type_line
- ✅ try_parse_channel_line

**建议补充**:
- ⬜ 本地化输出测试（德文、法文等）
- ⬜ 损坏/畸形输出恢复测试
- ⬜ 大输出性能测试（100+ BSSID）
- ⬜ 并发扫描测试

---

## 7. 相关文档与参考

- **ADR-022**: BSSID Acquisition bounded context 设计
- **Netsh 文档**: https://docs.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh
- **WLAN 命令**: https://docs.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh-wlan
- **Windows WLAN API**: https://docs.microsoft.com/en-us/windows/win32/api/wlanapi/
- **802.11 信道**: https://en.wikipedia.org/wiki/List_of_WLAN_channels
