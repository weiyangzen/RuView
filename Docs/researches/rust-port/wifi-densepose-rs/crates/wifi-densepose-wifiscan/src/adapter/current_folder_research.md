# WiFi-DensePose WiFiScan Adapter 模块研究文档

> **研究范围**: `rust-port/wifi-densepose-rs/crates/wifi-densepose-wifiscan/src/adapter`  
> **研究执行器**: kimi (k2p5)  
> **文档生成时间**: 2026-04-05

---

## 1. 场景与职责

### 1.1 模块定位

`adapter` 模块是 **BSSID Acquisition** 有界上下文（Bounded Context）的**基础设施层适配器**，负责将不同平台的 WiFi 扫描机制抽象为统一的领域对象 `BssidObservation`。该模块实现了六边形架构中的**端口适配器模式**（Port Adapter Pattern），将外部系统（操作系统 WiFi API）的异构接口转换为领域层可理解的通用语言。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **平台抽象** | 封装 Windows、macOS、Linux 三大平台的 WiFi 扫描差异 |
| **数据转换** | 将原始扫描输出（文本/JSON/二进制）解析为结构化领域对象 |
| **错误处理** | 统一处理进程执行失败、解析错误、权限问题等 |
| **性能分层** | 提供 Tier 1（子进程）和 Tier 2（原生 FFI）两种实现路径 |

### 1.3 架构上下文

```
┌─────────────────────────────────────────────────────────────────┐
│                    Application Layer                             │
│         (WindowsWifiPipeline / BssidRegistry)                   │
└──────────────────────────┬──────────────────────────────────────┘
                           │ uses
┌──────────────────────────▼──────────────────────────────────────┐
│                      Port Layer (WlanScanPort)                   │
│              trait: scan() -> Vec<BssidObservation>              │
└──────────────────────────┬──────────────────────────────────────┘
                           │ implements
┌──────────────────────────▼──────────────────────────────────────┐
│                    Adapter Layer (本模块)                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │NetshBssid    │  │WlanApiScanner│  │MacosCoreWlan │  ┌──────┐ │
│  │Scanner       │  │              │  │Scanner       │  │Linux │ │
│  │(Windows T1)  │  │(Windows T2)  │  │(macOS)       │  │Iw    │ │
│  └──────────────┘  └──────────────┘  └──────────────┘  │Scanner│ │
│                                                        └──────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 平台适配器矩阵

| 适配器 | 平台 | 实现机制 | 扫描频率 | 成熟度 |
|--------|------|----------|----------|--------|
| `NetshBssidScanner` | Windows | `netsh wlan show networks mode=bssid` 子进程 | ~2 Hz | 生产就绪 |
| `WlanApiScanner` | Windows | 包装 `NetshBssidScanner` + 异步支持 | ~2 Hz (当前) / 10-20 Hz (目标) | Tier 2 占位 |
| `MacosCoreWlanScanner` | macOS | `mac_wifi` Swift 辅助程序 (CoreWLAN) | ~10 Hz | 生产就绪 |
| `LinuxIwScanner` | Linux | `iw dev <iface> scan` 子进程 | 依赖权限 | 生产就绪 |

### 2.2 各功能点详细目的

#### 2.2.1 NetshBssidScanner (Windows Tier 1)

**目的**: 提供最广泛的 Windows 兼容性，无需额外依赖或驱动支持。

**设计约束**:
- 使用 `netsh.exe` 命令行工具，所有 Windows 版本均内置
- 同步阻塞 API，避免引入异步运行时依赖
- 纯文本解析，无外部序列化库依赖

#### 2.2.2 WlanApiScanner (Windows Tier 2)

**目的**: 为未来原生 WLAN API FFI 提供接口兼容的占位实现。

**当前状态**: 包装 `NetshBssidScanner` 并添加性能指标收集  
**目标状态**: 直接调用 `wlanapi.dll` 的 `WlanGetNetworkBssList` 等函数

**价值**:
- 扫描速率从 ~2 Hz 提升至 10-20 Hz
- 消除子进程创建开销
- 支持真正的异步扫描

#### 2.2.3 MacosCoreWlanScanner (macOS)

**目的**: 解决 macOS Sonoma 14.4+ 移除 `airport` CLI 工具的兼容性问题。

**关键挑战**:
- CoreWLAN 框架无稳定 C ABI，无法直接 FFI
- 采用 Swift 辅助程序方案（ADR-025 ORCA）
- 处理 macOS BSSID 隐私保护（MAC 地址归零）

#### 2.2.4 LinuxIwScanner (Linux)

**目的**: 支持基于 `iw` 工具的标准 Linux WiFi 扫描。

**权限模型**:
- `iw dev <iface> scan`: 需要 `CAP_NET_ADMIN`（通常 root）
- `iw dev <iface> scan dump`: 读取缓存结果，可能无需 root

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 BssidId (领域值对象)

```rust
// File: src/domain/bssid.rs
#[derive(Clone, Copy, Hash, Eq, PartialEq, Ord, PartialOrd)]
pub struct BssidId(pub [u8; 6]);

impl BssidId {
    pub fn parse(s: &str) -> Result<Self, WifiScanError> {
        // 解析 "aa:bb:cc:dd:ee:ff" 格式
        let parts: Vec<&str> = s.split(':').collect();
        // ... 6部分十六进制解析
    }
}
```

**关键设计**:
- 使用原始字节数组 `[u8; 6]` 而非字符串存储，内存高效
- 实现 `Copy` trait，便于在扫描循环中快速传递
- 提供 `Display` 实现输出标准 MAC 格式

#### 3.1.2 BssidObservation (扫描观测值)

```rust
// File: src/domain/bssid.rs
pub struct BssidObservation {
    pub bssid: BssidId,        // MAC 地址标识
    pub rssi_dbm: f64,         // 信号强度 (dBm)
    pub signal_pct: f64,       // 信号质量百分比 (0-100)
    pub channel: u8,           // 802.11 信道号
    pub band: BandType,        // 频段 (2.4/5/6 GHz)
    pub radio_type: RadioType, // 协议类型 (n/ac/ax/be)
    pub ssid: String,          // 网络名称
    pub timestamp: Instant,    // 观测时间戳
}
```

**信号转换公式**:
- `pct_to_dbm`: `dBm = (pct / 2.0) - 100.0` (Windows WLAN API 标准映射)
- `rssi_to_amplitude`: `amplitude = 10^((rssi_dbm + 100) / 20)`
- `pseudo_phase`: `(channel / 48.0) * π` (为下游管道提供伪相位数据)

#### 3.1.3 解析器中间结构

**Netsh 解析器** (`netsh_scanner.rs`):
```rust
#[derive(Default)]
struct BssidBlock {
    mac: Option<BssidId>,
    signal_pct: Option<f64>,
    radio_type: Option<RadioType>,
    band: Option<BandType>,
    channel: Option<u8>,
}
```

**Linux iw 解析器** (`linux_scanner.rs`):
```rust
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

#### 3.2.1 Netsh 扫描流程

```
scan_sync()
    │
    ├──▶ Command::new("netsh")
    │      .args(["wlan", "show", "networks", "mode=bssid"])
    │      .output()
    │
    ├──▶ 检查 exit status
    │
    └──▶ parse_netsh_output(stdout)
           │
           ├──▶ 逐行迭代输出
           │      ├── "SSID N : <name>" → 更新 current_ssid
           │      ├── "BSSID N : <mac>" → 刷新当前块，开始新块
           │      ├── "Signal : X%" → 填充 signal_pct
           │      ├── "Radio type : 802.11xx" → 填充 radio_type
           │      ├── "Band : X GHz" → 填充 band
           │      └── "Channel : N" → 填充 channel
           │
           └──▶ 行结束或新 BSSID → into_observation() → Vec<BssidObservation>
```

**解析器鲁棒性设计**:
- 使用 `" : "` (空格-冒号-空格) 作为分隔符，避免 MAC 地址中的冒号干扰
- 未知行静默跳过，支持本地化输出和格式变化
- 缺失字段使用合理默认值（如 signal_pct 默认 0.0）

#### 3.2.2 macOS 扫描流程

```
scan_sync()
    │
    ├──▶ Command::new(&self.helper_path)
    │      .arg("--scan-once")
    │      .output()
    │
    └──▶ parse_macos_scan_output(stdout)
           │
           ├──▶ 逐行处理 JSON 输出
           │      {"ssid":"...","bssid":"...","rssi":-52,"channel":36,...}
           │
           ├──▶ extract_string_field() / extract_number_field()
           │      轻量级手动 JSON 解析，避免 serde 依赖
           │
           └──▶ resolve_bssid()
                  │
                  ├── 真实 MAC 可用 → 直接使用
                  └── 归零 MAC (00:00:00:00:00:00) → synthetic_bssid()
                                                    │
                                                    └── FNV-1a 哈希生成确定性 MAC
                                                        设置本地管理位 (0x02)
                                                        清除组播位 (0x01)
```

**合成 BSSID 算法**:
```rust
fn synthetic_bssid(ssid: &str, channel: u8) -> BssidId {
    let mut hash: u64 = 0xcbf2_9ce4_8422_2325; // FNV-1a offset basis
    for &byte in ssid.as_bytes() {
        hash ^= u64::from(byte);
        hash = hash.wrapping_mul(0x0100_0000_01b3); // FNV prime
    }
    hash ^= u64::from(channel);
    hash = hash.wrapping_mul(0x0100_0000_01b3);
    
    let bytes = hash.to_le_bytes();
    let mut mac = [bytes[0], bytes[1], bytes[2], bytes[3], bytes[4], bytes[5]];
    mac[0] = (mac[0] | 0x02) & 0xFE; // 设置本地管理位，清除组播位
    BssidId(mac)
}
```

#### 3.2.3 Linux iw 扫描流程

```
scan_sync()
    │
    ├──▶ 构建参数: ["dev", interface, "scan"] 或 ["dev", interface, "scan", "dump"]
    │
    ├──▶ Command::new("iw").args(&args).output()
    │
    └──▶ parse_iw_scan_output(stdout)
           │
           ├──▶ 逐行处理
           │      "BSS aa:bb:cc:dd:ee:ff(on wlan0)" → 新 stanza 开始
           │      "\tSSID: <name>" → 提取 SSID
           │      "\tsignal: -52.00 dBm" → 提取信号强度
           │      "\tfreq: 5180" → 提取频率 → 推导信道
           │      "\tDS Parameter set: channel 6" → 直接提取信道
           │
           └──▶ flush() → BssidObservation
                  │
                  ├── 频率 → 信道转换 (freq_to_channel)
                  │      2412-2472 MHz → channels 1-13
                  │      2484 MHz → channel 14
                  │      5170-5885 MHz → channels 36-177
                  │      5955-7115 MHz → 6 GHz channels
                  │
                  └── 信号百分比计算: ((rssi_dbm + 100.0) * 2.0).clamp(0.0, 100.0)
```

### 3.3 协议与命令详情

#### 3.3.1 Windows netsh 命令

```bash
netsh wlan show networks mode=bssid
```

**输出格式**:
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
```

#### 3.3.2 Linux iw 命令

```bash
# 主动扫描（需要 root）
iw dev wlan0 scan

# 读取缓存结果（可能无需 root）
iw dev wlan0 scan dump
```

**输出格式**:
```
BSS aa:bb:cc:dd:ee:ff(on wlan0)
	TSF: 123456789 usec
	freq: 5180
	beacon interval: 100 TUs
	signal: -52.00 dBm
	SSID: HomeNetwork
	DS Parameter set: channel 36
```

#### 3.3.3 macOS Swift 辅助程序

**命令**: `mac_wifi --scan-once`  
**输出格式**: JSON Lines
```json
{"ssid":"HomeNetwork","bssid":"aa:bb:cc:dd:ee:ff","rssi":-52,"noise":-90,"channel":36,"band":"5GHz"}
```

**Swift 源码位置**: `v1/src/sensing/mac_wifi.swift`

---

## 4. 关键代码路径与文件引用

### 4.1 模块结构

```
src/adapter/
├── mod.rs                    # 模块入口，平台条件编译
├── netsh_scanner.rs          # Windows Tier 1 实现 (1167 lines)
├── wlanapi_scanner.rs        # Windows Tier 2 实现 (474 lines)
├── macos_scanner.rs          # macOS CoreWLAN 实现 (360 lines)
└── linux_scanner.rs          # Linux iw 实现 (359 lines)
```

### 4.2 关键代码路径

#### 4.2.1 扫描入口点

| 文件 | 行号 | 函数/结构 | 说明 |
|------|------|-----------|------|
| `netsh_scanner.rs` | 37-65 | `NetshBssidScanner::scan_sync()` | Windows 主扫描入口 |
| `wlanapi_scanner.rs` | 84-178 | `WlanApiScanner::scan_instrumented()` | Tier 2 扫描入口 |
| `macos_scanner.rs` | 45-93 | `MacosCoreWlanScanner::scan_sync()` | macOS 扫描入口 |
| `linux_scanner.rs` | 37-110 | `LinuxIwScanner::scan_sync()` | Linux 扫描入口 |

#### 4.2.2 解析器实现

| 文件 | 行号 | 函数 | 说明 |
|------|------|------|------|
| `netsh_scanner.rs` | 144-234 | `parse_netsh_output()` | 主解析器 |
| `netsh_scanner.rs` | 244-352 | `try_parse_*_line()` | 单行解析函数族 |
| `netsh_scanner.rs` | 82-117 | `BssidBlock::into_observation()` | 块到观测值转换 |
| `macos_scanner.rs` | 112-162 | `parse_macos_scan_output()` | JSON 解析器 |
| `macos_scanner.rs` | 222-265 | `extract_*_field()` | 轻量级 JSON 字段提取 |
| `linux_scanner.rs` | 168-224 | `parse_iw_scan_output()` | iw 输出解析器 |
| `linux_scanner.rs` | 122-159 | `BssStanza::flush()` | stanza 到观测值转换 |

#### 4.2.3 工具函数

| 文件 | 行号 | 函数 | 说明 |
|------|------|------|------|
| `netsh_scanner.rs` | 339-352 | `split_kv()` | 键值对分割（处理 MAC 中的冒号） |
| `linux_scanner.rs` | 227-238 | `freq_to_channel()` | 频率到信道转换 |
| `linux_scanner.rs` | 249-255 | `infer_radio_type_from_freq()` | 从频率推断协议类型 |
| `macos_scanner.rs` | 186-203 | `synthetic_bssid()` | 合成 MAC 地址生成 |

### 4.3 测试覆盖

每个适配器模块包含全面的单元测试：

| 文件 | 测试数量 | 关键测试场景 |
|------|----------|--------------|
| `netsh_scanner.rs` | ~40 | 多 SSID/多 BSSID、隐藏 SSID、Unicode、信号边界、CRLF 处理 |
| `wlanapi_scanner.rs` | ~15 | 指标计算、频率转换、Send/Sync 合规 |
| `macos_scanner.rs` | ~12 | 合成 BSSID 确定性、信号百分比钳制、JSON 解析 |
| `linux_scanner.rs` | ~10 | BSS stanza 解析、频率转换、缺失字段处理 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
adapter/
    ├── uses crate::domain::bssid::{BandType, BssidId, BssidObservation, RadioType}
    ├── uses crate::domain::frame::MultiApFrame (间接，通过 Registry)
    ├── uses crate::error::WifiScanError
    ├── uses crate::port::WlanScanPort (仅 wlanapi_scanner)
    └── uses std::process::Command, std::time::Instant
```

### 5.2 外部系统依赖

| 平台 | 外部程序 | 必需 | 权限要求 |
|------|----------|------|----------|
| Windows | `netsh.exe` | 是 | 无需额外权限 |
| Windows | `wlanapi.dll` (未来) | 否 | 标准用户 |
| macOS | `mac_wifi` (Swift 辅助程序) | 是 | 需编译并放置于 PATH |
| Linux | `iw` (iw 工具) | 是 | `CAP_NET_ADMIN` (主动扫描) |

### 5.3 Cargo.toml 特性标志

```toml
[features]
default = ["serde", "pipeline"]
serde = ["dep:serde"]
pipeline = []
wlanapi = ["dep:tokio"]  # 启用 Tier 2 异步扫描
```

### 5.4 平台条件编译

```rust
// mod.rs
#[cfg(target_os = "macos")]
pub mod macos_scanner;

#[cfg(target_os = "linux")]
pub mod linux_scanner;
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **macOS BSSID 隐私保护** | macOS Sonoma+ 返回 `00:00:00:00:00:00`，破坏 BSSID 身份识别 | 已实现合成 BSSID 方案，但可能导致同一物理 AP 被识别为多个 BSSID |
| **Linux 权限要求** | `iw scan` 需要 root，限制生产部署 | 提供 `use_dump()` 选项读取缓存结果 |
| **子进程开销** | Tier 1 扫描频率受限 (~2 Hz)，无法满足实时感知需求 | Tier 2 实现规划中 |

#### 6.1.2 中风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **netsh 输出格式变化** | Windows 更新可能改变输出格式，导致解析失败 | 解析器设计为"最佳努力"，未知行静默跳过 |
| **Swift 辅助程序依赖** | macOS 需要额外编译步骤 | 文档说明编译和部署流程 |
| **信道频率映射不完整** | 6 GHz 新信道可能未覆盖 | 使用范围匹配而非穷举列表 |

### 6.2 边界条件

#### 6.2.1 输入边界

- **空输出处理**: 所有解析器正确处理空字符串或仅空白字符的输出
- **最大 BSSID 数量**: 受 `BssidRegistry::max_bssids` 限制（默认 32）
- **历史记录深度**: 每个 BSSID 保留最近 128 个 RSSI 样本

#### 6.2.2 性能边界

- **扫描频率上限**: Tier 1 约 2 Hz（受子进程创建开销限制）
- **解析吞吐量**: 经测试可处理 >1000 帧/秒（见 `orchestrator.rs` 基准测试）
- **内存使用**: 32 BSSIDs × 128 样本 × 8 字节 ≈ 32 KB 每注册表

### 6.3 改进建议

#### 6.3.1 高优先级

1. **完成 Tier 2 Windows 实现**
   - 实现 `wlanapi.dll` FFI 绑定
   - 目标: 10-20 Hz 扫描频率
   - 参考代码: `wlanapi_scanner.rs` 第 304-340 行的 FFI 占位注释

2. **增强 macOS 辅助程序**
   - 当前 `mac_wifi.swift` 仅输出当前连接 AP
   - 需扩展为完整扫描模式（使用 `CWInterface.scanForNetworks()`）

3. **添加错误重试和退避**
   - 当前实现单次失败即返回错误
   - 建议添加指数退避重试机制

#### 6.3.2 中优先级

4. **统一解析器框架**
   - 当前三个解析器独立实现，存在重复逻辑
   - 建议抽象通用行解析框架

5. **增强测试覆盖**
   - 添加模糊测试（fuzzing）验证解析器鲁棒性
   - 添加集成测试（需模拟外部命令）

6. **支持更多 Linux 扫描后端**
   - `wpa_supplicant` D-Bus 接口（无需 root）
   - `NetworkManager` D-Bus 接口
   - 原始 802.11 帧捕获（需 monitor mode）

#### 6.3.3 低优先级

7. **信号强度校准**
   - 不同厂商的 RSSI 到百分比映射存在差异
   - 考虑添加厂商特定校准表

8. **扫描调度优化**
   - 实现自适应扫描频率（动态环境增加频率，静态环境降低频率）
   - 协调多个消费者避免重复扫描

---

## 7. 附录

### 7.1 相关 ADR 文档

- **ADR-022**: BSSID Acquisition Bounded Context（本模块核心设计依据）
- **ADR-025**: ORCA — macOS CoreWLAN WiFi Sensing（macOS 适配器设计依据）

### 7.2 跨引用文件

| 引用路径 | 关系 |
|----------|------|
| `src/domain/bssid.rs` | 领域值对象定义 |
| `src/domain/registry.rs` | BSSID 注册表（扫描数据消费者） |
| `src/domain/frame.rs` | MultiApFrame（扫描数据聚合结果） |
| `src/port/scan_port.rs` | WlanScanPort trait（适配器接口契约） |
| `src/error.rs` | 统一错误类型定义 |
| `src/pipeline/orchestrator.rs` | 扫描数据主要消费者 |
| `v1/src/sensing/mac_wifi.swift` | macOS Swift 辅助程序源码 |

### 7.3 代码统计

| 文件 | 代码行数 | 测试行数 | 测试覆盖率 |
|------|----------|----------|------------|
| `netsh_scanner.rs` | ~400 | ~767 | ~65% |
| `wlanapi_scanner.rs` | ~250 | ~224 | ~47% |
| `macos_scanner.rs` | ~200 | ~160 | ~44% |
| `linux_scanner.rs` | ~180 | ~179 | ~50% |

---

*文档结束*
